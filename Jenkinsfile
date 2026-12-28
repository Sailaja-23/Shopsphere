
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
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
                        -t ${IMAGE_NAME}:build-${BUILD_NUMBER} .

                    docker images ${IMAGE_NAME}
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
                        set -eu
                        set +x

                        SSH_OPTIONS="-i $SSH_KEY \
                            -o IdentitiesOnly=yes \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes"

                        echo "Preparing remote deployment directory"

                        ssh $SSH_OPTIONS \
                            "$SSH_USER@$REMOTE_HOST" \
                            "mkdir -p $REMOTE_DIR"

                        echo "Transferring environment file securely"

                        scp -i "$SSH_KEY" \
                            -o IdentitiesOnly=yes \
                            -o StrictHostKeyChecking=yes \
                            "$ENV_FILE" \
                            "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/.env.docker.tmp"

                        echo "Transferring Docker Compose configuration"

                        scp -i "$SSH_KEY" \
                            -o IdentitiesOnly=yes \
                            -o StrictHostKeyChecking=yes \
                            docker-compose.yml \
                            "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/docker-compose.yml"

                        echo "Transferring Jenkins-built Docker image"

                        docker save ${IMAGE_NAME}:build-${BUILD_NUMBER} | \
                            gzip | \
                            ssh $SSH_OPTIONS \
                            "$SSH_USER@$REMOTE_HOST" \
                            "gunzip | docker load"

                        echo "Configuring remote deployment"

                        ssh $SSH_OPTIONS \
                            "$SSH_USER@$REMOTE_HOST" \
                            "mv $REMOTE_DIR/.env.docker.tmp $REMOTE_DIR/.env.docker && chmod 600 $REMOTE_DIR/.env.docker"

                        echo "Starting PostgreSQL and deploying application"

                        ssh $SSH_OPTIONS \
                            "$SSH_USER@$REMOTE_HOST" \
                            "DEPLOY_IMAGE_TAG=build-${BUILD_NUMBER} bash -s" <<'REMOTE_SCRIPT'

                        set -eu

                        cd /home/ubuntu/Shopsphere

                        export DEPLOY_IMAGE_TAG

                        chmod 600 .env.docker

                        echo "Validating Docker Compose configuration"

                        docker compose -p shopsphere config --quiet

                        echo "Starting PostgreSQL"

                        docker compose -p shopsphere up -d db

                        echo "Waiting for PostgreSQL health"

                        DB_HEALTHY=false

                        for i in $(seq 1 30); do

                            DB_STATUS=$(docker inspect \
                                --format '{{.State.Health.Status}}' \
                                shopsphere-db 2>/dev/null || true)

                            if [ "$DB_STATUS" = "healthy" ]; then
                                DB_HEALTHY=true
                                break
                            fi

                            sleep 2
                        done

                        if [ "$DB_HEALTHY" != "true" ]; then
                            echo "PostgreSQL failed to become healthy"
                            docker compose -p shopsphere logs --tail=80 db
                            exit 1
                        fi

                        echo "PostgreSQL is healthy"

                        echo "Deploying FastAPI application"

                        docker compose -p shopsphere up \
                            -d \
                            --no-build \
                            --no-deps \
                            --force-recreate \
                            app

                        echo "Verifying application through Nginx"

                        APP_HEALTHY=false

                        for i in $(seq 1 30); do

                            if curl -fsS --max-time 5 \
                                http://127.0.0.1/health; then

                                echo
                                echo "ShopSphere health check passed"

                                APP_HEALTHY=true
                                break
                            fi

                            sleep 2
                        done

                        if [ "$APP_HEALTHY" != "true" ]; then

                            echo "ShopSphere health check failed"

                            docker compose -p shopsphere ps

                            docker compose -p shopsphere logs \
                                --tail=80 app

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

            echo 'ShopSphere CI/CD pipeline execution completed.'
        }

        success {
            echo 'ShopSphere CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'ShopSphere CI/CD pipeline failed.'
        }
    }
}

