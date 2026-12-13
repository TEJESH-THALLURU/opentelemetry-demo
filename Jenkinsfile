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
        string(
            name: 'HOST_PORT',
            defaultValue: '8085',
            description: 'Host port mapped to frontend-proxy (avoid 8080 if Jenkins runs on 8080)'
        )
        booleanParam(
            name: 'CLEAN_BUILD',
            defaultValue: false,
            description: 'Rebuild frontend and frontend-proxy Docker images without cache'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Preflight') {
            steps {
                script {
                    env.DEPLOY_SERVER_HOST = (params.SERVER_HOST ?: 'localhost').trim() ?: 'localhost'
                    env.DEPLOY_HOST_PORT = (params.HOST_PORT ?: '8085').trim() ?: '8085'
                    env.BUILD_FLAGS = params.CLEAN_BUILD ? '--no-cache' : ''
                }
                sh '''
                    set -eu
                    docker version
                    if ! docker buildx version >/dev/null 2>&1; then
                        echo "docker buildx plugin not found; installing buildx v0.39.1 into ${HOME}/.docker/cli-plugins..."
                        arch="$(uname -m)"
                        case "${arch}" in
                            x86_64|amd64) buildx_arch="amd64" ;;
                            aarch64|arm64) buildx_arch="arm64" ;;
                            *) echo "Unsupported architecture: ${arch}"; exit 1 ;;
                        esac
                        mkdir -p "${HOME}/.docker/cli-plugins"
                        curl -fsSL "https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-${buildx_arch}" \
                            -o "${HOME}/.docker/cli-plugins/docker-buildx"
                        chmod +x "${HOME}/.docker/cli-plugins/docker-buildx"
                    fi
                    docker buildx version
                    docker network inspect opentelemetry-demo >/dev/null 2>&1 || docker network create --driver bridge opentelemetry-demo
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    set -eu
                    export DOCKER_BUILDKIT=1
                    set -a
                    . ./.env
                    [ -f ./.env.override ] && . ./.env.override
                    set +a

                    build_img() {
                        svc="$1"
                        df="$2"
                        echo "=== Building ${IMAGE_NAME}:${DEMO_VERSION}-${svc} (${df}) ==="
                        docker build ${BUILD_FLAGS:-} -f "${df}" -t "${IMAGE_NAME}:${DEMO_VERSION}-${svc}" .
                    }

                    build_img frontend "${FRONTEND_DOCKERFILE}"
                    build_img frontend-proxy "${FRONTEND_PROXY_DOCKERFILE}"
                '''
            }
        }

        stage('Deploy Containers') {
            steps {
                sh '''
                    set -eu
                    export DOCKER_BUILDKIT=1
                    set -a
                    . ./.env
                    [ -f ./.env.override ] && . ./.env.override
                    set +a

                    PUBLIC_OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://${DEPLOY_SERVER_HOST:-localhost}:${DEPLOY_HOST_PORT:-8085}/otlp-http/v1/traces"

                    run_svc() {
                        name="$1"
                        shift
                        docker rm -f "${name}" >/dev/null 2>&1 || true
                        docker run -d \
                            --name "${name}" \
                            --network opentelemetry-demo \
                            --restart unless-stopped \
                            --log-driver json-file \
                            --log-opt max-size=5m \
                            --log-opt max-file=2 \
                            "$@"
                    }

                    run_svc frontend \
                        --memory 250m \
                        -e "PORT=${FRONTEND_PORT}" \
                        -e "FRONTEND_ADDR=${FRONTEND_ADDR}" \
                        -e "AD_ADDR=${AD_ADDR}" \
                        -e "CART_ADDR=${CART_ADDR}" \
                        -e "CHECKOUT_ADDR=${CHECKOUT_ADDR}" \
                        -e "CURRENCY_ADDR=${CURRENCY_ADDR}" \
                        -e "PRODUCT_CATALOG_ADDR=${PRODUCT_CATALOG_ADDR}" \
                        -e "RECOMMENDATION_ADDR=${RECOMMENDATION_ADDR}" \
                        -e "SHIPPING_ADDR=${SHIPPING_ADDR}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "ENV_PLATFORM=${ENV_PLATFORM}" \
                        -e "OTEL_SERVICE_NAME=frontend" \
                        -e "PUBLIC_OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=${PUBLIC_OTEL_EXPORTER_OTLP_TRACES_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "WEB_OTEL_SERVICE_NAME=frontend-web" \
                        -e "OTEL_COLLECTOR_HOST=${OTEL_COLLECTOR_HOST}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-frontend"

                    run_svc frontend-proxy \
                        --memory 65m \
                        -p "${DEPLOY_HOST_PORT:-8085}:${ENVOY_PORT}" \
                        -p 10000:10000 \
                        -e "FRONTEND_PORT=${FRONTEND_PORT}" \
                        -e "FRONTEND_HOST=${FRONTEND_HOST}" \
                        -e "LOCUST_WEB_HOST=${LOCUST_WEB_HOST}" \
                        -e "LOCUST_WEB_PORT=${LOCUST_WEB_PORT}" \
                        -e "GRAFANA_PORT=${GRAFANA_PORT}" \
                        -e "GRAFANA_HOST=${GRAFANA_HOST}" \
                        -e "JAEGER_PORT=${JAEGER_PORT}" \
                        -e "JAEGER_HOST=${JAEGER_HOST}" \
                        -e "OTEL_COLLECTOR_HOST=${OTEL_COLLECTOR_HOST}" \
                        -e "IMAGE_PROVIDER_HOST=${IMAGE_PROVIDER_HOST}" \
                        -e "IMAGE_PROVIDER_PORT=${IMAGE_PROVIDER_PORT}" \
                        -e "OTEL_COLLECTOR_PORT_GRPC=${OTEL_COLLECTOR_PORT_GRPC}" \
                        -e "OTEL_COLLECTOR_PORT_HTTP=${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=frontend-proxy" \
                        -e "ENVOY_PORT=${ENVOY_PORT}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "FLAGD_UI_HOST=${FLAGD_UI_HOST}" \
                        -e "FLAGD_UI_PORT=${FLAGD_UI_PORT}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-frontend-proxy"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    set -eu
                    docker ps --filter "network=opentelemetry-demo" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
                    if command -v curl >/dev/null 2>&1; then
                        for i in $(seq 1 12); do
                            if curl -fsS "http://localhost:${DEPLOY_HOST_PORT:-8085}" >/dev/null 2>&1; then
                                echo "Frontend proxy is reachable on port ${DEPLOY_HOST_PORT:-8085}."
                                exit 0
                            fi
                            echo "Waiting for frontend proxy on port ${DEPLOY_HOST_PORT:-8085} (attempt $i/12)..."
                            sleep 5
                        done
                        echo "Frontend proxy did not respond on port ${DEPLOY_HOST_PORT:-8085} in time."
                        docker logs frontend --tail 30 || true
                        docker logs frontend-proxy --tail 30 || true
                        exit 1
                    else
                        echo "curl not found; skipping HTTP health check."
                    fi
                '''
            }
        }
    }

    post {
        failure {
            sh 'docker ps -a --filter "network=opentelemetry-demo" || true'
        }
        success {
            echo "Frontend & Frontend Proxy deployed. Demo UI: http://${env.DEPLOY_SERVER_HOST}:${env.DEPLOY_HOST_PORT}"
        }
    }
}
