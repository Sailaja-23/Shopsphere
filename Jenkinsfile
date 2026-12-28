
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    environment {
        DATABASE_URL = 'sqlite://'
        PIP_DISABLE_PIP_VERSION_CHECK = '1'

        IMAGE_NAME = 'shopsphere'
        REMOTE_HOST = '3.107.56.146'
        REMOTE_DIR = '/home/ubuntu/Shopsphere'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    set -eu

                    python3 -m venv .venv
                    . .venv/bin/activate

                    pip install -r requirements-dev.txt
                '''
            }
        }

        stage('Run Tests and Coverage') {
            steps {
                sh '''
                    set -eu

                    . .venv/bin/activate
                    mkdir -p reports

                    pytest -v \
                        --junitxml=reports/junit.xml \
                        --cov=app \
                        --cov-report=term-missing \
                        --cov-report=xml:reports/coverage.xml \
                        --cov-report=html:reports/htmlcov
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu

                    docker build \
                        -t "${IMAGE_NAME}:build-${BUILD_NUMBER}" .

                    docker images "${IMAGE_NAME}"
                '''
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'shopsphere-env',
                        variable: 'ENV_FILE'
                    ),
                    sshUserPrivateKey(
                        credentialsId: 'shopsphere-ec2-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        #!/usr/bin/env bash
                        set -Eeuo pipefail

                        set +x

                        IMAGE_TAG="build-${BUILD_NUMBER}"

                        ssh_ec2() {
                            ssh -i "$SSH_KEY" \
                                -o IdentitiesOnly=yes \
                                -o BatchMode=yes \
                                -o StrictHostKeyChecking=yes \
                                "$SSH_USER@$REMOTE_HOST" "$@"
                        }

                        echo "Preparing remote deployment directory"

                        ssh_ec2 "mkdir -p '$REMOTE_DIR' && chmod 750 '$REMOTE_DIR'"

                        echo "Transferring environment file securely"

                        scp -i "$SSH_KEY" \
                            -o IdentitiesOnly=yes \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            "$ENV_FILE" \
                            "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/.env.docker.tmp"

                        echo "Transferring Docker Compose configuration"

                        scp -i "$SSH_KEY" \
                            -o IdentitiesOnly=yes \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            docker-compose.yml \
                            "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/docker-compose.yml"

                        echo "Transferring Jenkins-built Docker image"

                        docker save "${IMAGE_NAME}:${IMAGE_TAG}" |
                            gzip -1 |
                            ssh -i "$SSH_KEY" \
                                -o IdentitiesOnly=yes \
                                -o BatchMode=yes \
                                -o StrictHostKeyChecking=yes \
                                "$SSH_USER@$REMOTE_HOST" \
                                'gunzip | docker load'

                        echo "Starting remote deployment"

                        ssh_ec2 "bash -s -- '$IMAGE_TAG'" <<'REMOTE_SCRIPT'
                        set -Eeuo pipefail

                        IMAGE_TAG="$1"

                        cd /home/ubuntu/Shopsphere

                        echo "Configuring deployment files"

                        mv .env.docker.tmp .env.docker
                        chmod 600 .env.docker

                        export DEPLOY_IMAGE_TAG="$IMAGE_TAG"

                        echo "Validating Docker Compose configuration"

                        docker compose -p shopsphere config --quiet

                        echo "Starting PostgreSQL"

                        docker compose -p shopsphere up -d db

                        echo "Waiting for PostgreSQL health"

                        DB_READY=false

                        for attempt in $(seq 1 30); do
                            DB_STATUS=$(docker inspect \
                                --format '{{.State.Health.Status}}' \
                                shopsphere-db 2>/dev/null || true)

                            if [ "$DB_STATUS" = "healthy" ]; then
                                DB_READY=true
                                echo "PostgreSQL is healthy"
                                break
                            fi

                            echo "PostgreSQL status: ${DB_STATUS:-starting}"
                            sleep 2
                        done

                        if [ "$DB_READY" != "true" ]; then
                            echo "PostgreSQL failed to become healthy"
                            docker compose -p shopsphere logs --tail=100 db
                            exit 1
                        fi

                        echo "Deploying FastAPI application"

                        docker compose -p shopsphere up \
                            -d \
                            --no-build \
                            --force-recreate \
                            app

                        echo "Waiting for application container health"

                        APP_READY=false

                        for attempt in $(seq 1 30); do
                            APP_STATUS=$(docker inspect \
                                --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
                                shopsphere-api 2>/dev/null || true)

                            if [ "$APP_STATUS" = "healthy" ]; then
                                APP_READY=true
                                echo "FastAPI container is healthy"
                                break
                            fi

                            echo "Application status: ${APP_STATUS:-starting}"
                            sleep 2
                        done

                        if [ "$APP_READY" != "true" ]; then
                            echo "FastAPI container failed health check"
                            docker compose -p shopsphere logs --tail=100 app
                            exit 1
                        fi

                        echo "Verifying application through Nginx"

                        HEALTHY=false

                        for attempt in $(seq 1 30); do
                            if RESPONSE=$(curl -fsS \
                                --max-time 5 \
                                http://127.0.0.1/health 2>/dev/null); then

                                echo "$RESPONSE"

                                if echo "$RESPONSE" | grep -q '"status":"healthy"'; then
                                    HEALTHY=true
                                    break
                                fi
                            fi

                            echo "Health check attempt $attempt failed; retrying..."
                            sleep 2
                        done

                        if [ "$HEALTHY" != "true" ]; then
                            echo "Application health check failed"
                            docker compose -p shopsphere logs --tail=100 app
                            exit 1
                        fi

                        echo "Final container status"

                        docker compose -p shopsphere ps

                        echo "ShopSphere deployment successful"
REMOTE_SCRIPT
                    '''
                }
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'reports/junit.xml',
                allowEmptyResults: true
            )

            archiveArtifacts(
                artifacts: 'reports/**',
                allowEmptyArchive: true
            )
        }

        success {
            echo 'ShopSphere CI/CD pipeline completed successfully.'
            echo 'Application: http://3.107.56.146/'
            echo 'Health check: http://3.107.56.146/health'
        }

        failure {
            echo 'ShopSphere CI/CD pipeline failed. Check the failed stage above.'
        }
    }
}
