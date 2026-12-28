pipeline {
    agent any

    options {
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
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements-dev.txt
                '''
            }
        }

        stage('Run Tests and Coverage') {
            steps {
                sh '''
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
                    docker build \
                      -t ${IMAGE_NAME}:build-${BUILD_NUMBER} .
                    docker images ${IMAGE_NAME}
                '''
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([
                    file(credentialsId: 'shopsphere-env', variable: 'ENV_FILE'),
                    sshUserPrivateKey(
                        credentialsId: 'shopsphere-ec2-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        set +x

                        export DEPLOY_IMAGE_TAG="build-${BUILD_NUMBER}"
                        SSH_OPTS="-i $SSH_KEY -o BatchMode=yes -o StrictHostKeyChecking=yes"

                        echo "Preparing remote deployment directory"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                          "mkdir -p $REMOTE_DIR"

                        echo "Transferring environment file securely"
                        scp $SSH_OPTS "$ENV_FILE" \
                          "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/.env.docker.tmp"

                        echo "Transferring Docker Compose configuration"
                        scp $SSH_OPTS docker-compose.yml \
                          "$SSH_USER@$REMOTE_HOST:$REMOTE_DIR/docker-compose.yml"

                        echo "Transferring Jenkins-built Docker image"
                        docker save "${IMAGE_NAME}:${DEPLOY_IMAGE_TAG}" |
                          gzip -1 |
                          ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                            'gunzip | docker load'

                        echo "Configuring remote deployment"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                          "cd $REMOTE_DIR && \
                           mv .env.docker.tmp .env.docker && \
                           chmod 600 .env.docker && \
                           export DEPLOY_IMAGE_TAG=$DEPLOY_IMAGE_TAG && \
                           docker compose -p shopsphere config --quiet"

                        echo "Starting PostgreSQL"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                          "cd $REMOTE_DIR && \
                           export DEPLOY_IMAGE_TAG=$DEPLOY_IMAGE_TAG && \
                           docker compose -p shopsphere up -d db"

                        echo "Waiting for PostgreSQL health"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" 'for i in $(seq 1 30); do
                            status=$(docker inspect --format="{{.State.Health.Status}}" shopsphere-db 2>/dev/null || true)
                            if [ "$status" = "healthy" ]; then
                                echo "PostgreSQL is healthy"
                                exit 0
                            fi
                            sleep 5
                        done
                        echo "PostgreSQL did not become healthy"
                        docker logs --tail 80 shopsphere-db
                        exit 1'

                        echo "Deploying FastAPI application"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                          "cd $REMOTE_DIR && \
                           export DEPLOY_IMAGE_TAG=$DEPLOY_IMAGE_TAG && \
                           docker compose -p shopsphere up -d --no-build --force-recreate app"

                        echo "Verifying application through Nginx"
                        ssh $SSH_OPTS "$SSH_USER@$REMOTE_HOST" \
                          "cd $REMOTE_DIR && \
                           for i in \$(seq 1 30); do
                               if curl -fsS http://127.0.0.1/health; then
                                   echo
                                   echo 'ShopSphere deployment successful'
                                   docker compose -p shopsphere ps
                                   exit 0
                               fi
                               sleep 5
                           done
                           docker compose -p shopsphere logs --tail=80 app
                           exit 1"
                    '''
                }
            }
        }
    }

    post {
        always {
            junit testResults: 'reports/junit.xml', allowEmptyResults: true
            archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
            echo 'ShopSphere CI/CD pipeline execution completed.'
        }

        success {
            echo 'ShopSphere CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'ShopSphere CI/CD pipeline failed.'
        }
    }
}
