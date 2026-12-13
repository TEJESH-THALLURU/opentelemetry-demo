pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        string(
            name: 'SERVER_HOST',
            defaultValue: 'localhost',
            description: 'Hostname or IP of the Linux server (used for browser telemetry endpoint)'
        )
        choice(
            name: 'COMPOSE_FILE',
            choices: ['docker-compose.yml', 'docker-compose.minimal.yml'],
            description: 'Docker Compose file (full or minimal stack)'
        )
        booleanParam(
            name: 'CLEAN_BUILD',
            defaultValue: false,
            description: 'Rebuild all service Docker images without cache'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare & Preflight') {
            steps {
                script {
                    def composeFile = params.COMPOSE_FILE ?: 'docker-compose.yml'
                    def serverHost = (params.SERVER_HOST ?: 'localhost').trim()
                    env.DEPLOY_COMPOSE_FILE = composeFile
                    env.DEPLOY_SERVER_HOST = serverHost
                    env.COMPOSE_CMD = "docker compose -f ${composeFile} --env-file .env --env-file .env.override --env-file .env.deploy"
                }
                sh '''
                    set -eu
                    docker version
                    docker compose version
                    printf 'PUBLIC_OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://%s:8080/otlp-http/v1/traces\n' "${DEPLOY_SERVER_HOST}" > .env.deploy
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    env.BUILD_FLAGS = params.CLEAN_BUILD ? '--no-cache' : ''
                }
                sh '''
                    set -eu
                    ${COMPOSE_CMD} build ${BUILD_FLAGS}
                '''
            }
        }

        stage('Deploy Services') {
            steps {
                sh '''
                    set -eu
                    ${COMPOSE_CMD} up -d --force-recreate --remove-orphans
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    set -eu
                    ${COMPOSE_CMD} ps
                    if command -v curl >/dev/null 2>&1; then
                        for i in $(seq 1 12); do
                            if curl -fsS http://localhost:8080 >/dev/null 2>&1; then
                                echo "Frontend proxy is reachable on port 8080."
                                exit 0
                            fi
                            echo "Waiting for frontend proxy on port 8080 (attempt $i/12)..."
                            sleep 5
                        done
                        echo "Frontend proxy did not respond on port 8080 in time."
                        exit 1
                    else
                        echo "curl not found; skipping HTTP health check."
                    fi
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f .env.deploy'
        }
        failure {
            sh '''
                docker compose -f "${DEPLOY_COMPOSE_FILE:-docker-compose.yml}" \
                    --env-file .env \
                    --env-file .env.override \
                    ps || true
            '''
        }
        success {
            echo "All Dockerized services deployed. Demo UI: http://${env.DEPLOY_SERVER_HOST}:8080"
        }
    }
}
