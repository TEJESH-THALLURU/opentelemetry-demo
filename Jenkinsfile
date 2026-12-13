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
            description: 'Rebuild all service Docker images without cache'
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
                    if [ -r /proc/sys/vm/max_map_count ] && [ "$(cat /proc/sys/vm/max_map_count)" -lt 262144 ]; then
                        sudo -n sysctl -w vm.max_map_count=262144 >/dev/null 2>&1 || \
                            echo "WARNING: vm.max_map_count is $(cat /proc/sys/vm/max_map_count) (< 262144); OpenSearch may require: sudo sysctl -w vm.max_map_count=262144"
                    fi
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
                        shift 2
                        echo "=== Building ${IMAGE_NAME}:${DEMO_VERSION}-${svc} (${df}) ==="
                        docker build ${BUILD_FLAGS:-} -f "${df}" "$@" -t "${IMAGE_NAME}:${DEMO_VERSION}-${svc}" .
                    }

                    build_img accounting "${ACCOUNTING_DOCKERFILE}"
                    build_img ad "${AD_DOCKERFILE}" --build-arg "OTEL_JAVA_AGENT_VERSION=${OTEL_JAVA_AGENT_VERSION}"
                    build_img cart "${CART_DOCKERFILE}"
                    build_img checkout "${CHECKOUT_DOCKERFILE}"
                    build_img currency "${CURRENCY_DOCKERFILE}" --build-arg "OPENTELEMETRY_CPP_VERSION=${OPENTELEMETRY_CPP_VERSION}"
                    build_img email "${EMAIL_DOCKERFILE}"
                    build_img fraud-detection "${FRAUD_DOCKERFILE}" --build-arg "OTEL_JAVA_AGENT_VERSION=${OTEL_JAVA_AGENT_VERSION}"
                    build_img frontend "${FRONTEND_DOCKERFILE}"
                    build_img frontend-proxy "${FRONTEND_PROXY_DOCKERFILE}"
                    build_img image-provider "${IMAGE_PROVIDER_DOCKERFILE}"
                    build_img load-generator "${LOAD_GENERATOR_DOCKERFILE}"
                    build_img payment "${PAYMENT_DOCKERFILE}"
                    build_img product-catalog "${PRODUCT_CATALOG_DOCKERFILE}"
                    build_img quote "${QUOTE_DOCKERFILE}"
                    build_img recommendation "${RECOMMENDATION_DOCKERFILE}"
                    build_img shipping "${SHIPPING_DOCKERFILE}"
                    build_img flagd-ui "${FLAGD_UI_DOCKERFILE}"
                    build_img kafka "${KAFKA_DOCKERFILE}" --build-arg "OTEL_JAVA_AGENT_VERSION=${OTEL_JAVA_AGENT_VERSION}"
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

                    # 1. Base dependencies & telemetry backends
                    run_svc opensearch \
                        --memory 1.1g \
                        --ulimit memlock=-1:-1 \
                        --ulimit nofile=65536:65536 \
                        -e "cluster.name=demo-cluster" \
                        -e "node.name=demo-node" \
                        -e "bootstrap.memory_lock=true" \
                        -e "discovery.type=single-node" \
                        -e "OPENSEARCH_JAVA_OPTS=-Xms300m -Xmx300m" \
                        -e "DISABLE_INSTALL_DEMO_CONFIG=true" \
                        -e "DISABLE_SECURITY_PLUGIN=true" \
                        "${OPENSEARCH_IMAGE}"

                    run_svc jaeger \
                        --memory 1200m \
                        -e "METRICS_STORAGE_TYPE=prometheus" \
                        "${JAEGERTRACING_IMAGE}" \
                        --memory.max-traces=25000 \
                        --query.base-path=/jaeger/ui \
                        "--prometheus.server-url=http://${PROMETHEUS_ADDR}" \
                        --prometheus.query.normalize-calls=true \
                        --prometheus.query.normalize-duration=true

                    run_svc prometheus \
                        --memory 300m \
                        -p "${PROMETHEUS_PORT}:${PROMETHEUS_PORT}" \
                        -v "${PWD}/src/prometheus/prometheus-config.yaml:/etc/prometheus/prometheus-config.yaml" \
                        "${PROMETHEUS_IMAGE}" \
                        --web.console.templates=/etc/prometheus/consoles \
                        --web.console.libraries=/etc/prometheus/console_libraries \
                        --storage.tsdb.retention.time=1h \
                        --config.file=/etc/prometheus/prometheus-config.yaml \
                        --storage.tsdb.path=/prometheus \
                        --web.enable-lifecycle \
                        --web.route-prefix=/ \
                        --web.enable-otlp-receiver \
                        --enable-feature=exemplar-storage

                    run_svc grafana \
                        --memory 120m \
                        -e "GF_INSTALL_PLUGINS=grafana-opensearch-datasource" \
                        -v "${PWD}/src/grafana/grafana.ini:/etc/grafana/grafana.ini" \
                        -v "${PWD}/src/grafana/provisioning/:/etc/grafana/provisioning/" \
                        "${GRAFANA_IMAGE}"

                    run_svc valkey-cart \
                        --memory 20m \
                        --user valkey \
                        "${VALKEY_IMAGE}"

                    run_svc postgresql \
                        -e "POSTGRES_USER=root" \
                        -e "POSTGRES_PASSWORD=otel" \
                        -e "POSTGRES_DB=otel" \
                        -v "${PWD}/src/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql" \
                        "${POSTGRES_IMAGE}"

                    run_svc flagd \
                        --memory 75m \
                        -e "FLAGD_OTEL_COLLECTOR_URI=${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_GRPC}" \
                        -e "FLAGD_METRICS_EXPORTER=otel" \
                        -e "GOMEMLIMIT=60MiB" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=flagd" \
                        -v "${PWD}/src/flagd:/etc/flagd" \
                        "${FLAGD_IMAGE}" \
                        start --uri file:./etc/flagd/demo.flagd.json

                    # Wait for OpenSearch before starting otel-collector
                    for i in $(seq 1 20); do
                        if docker exec opensearch curl -sf http://localhost:9200/_cluster/health 2>/dev/null | grep -Eq '"status":"(green|yellow)"'; then
                            echo "OpenSearch is healthy."
                            break
                        fi
                        if [ "$i" -eq 20 ]; then
                            echo "OpenSearch did not become healthy in time."
                            docker logs opensearch --tail 30 || true
                            exit 1
                        fi
                        sleep 5
                    done

                    # 2. Collector & Kafka
                    run_svc otel-collector \
                        --memory 200m \
                        --user 0:0 \
                        -v "${HOST_FILESYSTEM}:/hostfs:ro" \
                        -v "${DOCKER_SOCK}:/var/run/docker.sock:ro" \
                        -v "${PWD}/src/otel-collector/otelcol-config.yml:/etc/otelcol-config.yml" \
                        -v "${PWD}/src/otel-collector/otelcol-config-extras.yml:/etc/otelcol-config-extras.yml" \
                        -e "FRONTEND_PROXY_ADDR=${FRONTEND_PROXY_ADDR}" \
                        -e "IMAGE_PROVIDER_HOST=${IMAGE_PROVIDER_HOST}" \
                        -e "IMAGE_PROVIDER_PORT=${IMAGE_PROVIDER_PORT}" \
                        -e "HOST_FILESYSTEM=${HOST_FILESYSTEM}" \
                        -e "OTEL_COLLECTOR_HOST=${OTEL_COLLECTOR_HOST}" \
                        -e "OTEL_COLLECTOR_PORT_GRPC=${OTEL_COLLECTOR_PORT_GRPC}" \
                        -e "OTEL_COLLECTOR_PORT_HTTP=${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "GOMEMLIMIT=160MiB" \
                        "${COLLECTOR_CONTRIB_IMAGE}" \
                        --config=/etc/otelcol-config.yml \
                        --config=/etc/otelcol-config-extras.yml

                    run_svc kafka \
                        --memory 620m \
                        -e "KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://${KAFKA_HOST}:9092" \
                        -e "KAFKA_LISTENERS=PLAINTEXT://${KAFKA_HOST}:9092,CONTROLLER://${KAFKA_HOST}:9093" \
                        -e "KAFKA_CONTROLLER_QUORUM_VOTERS=1@${KAFKA_HOST}:9093" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=kafka" \
                        -e "KAFKA_HEAP_OPTS=-Xmx400m -Xms400m" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-kafka"

                    # 3. Core microservices
                    run_svc flagd-ui \
                        --memory 100m \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=flagd-ui" \
                        -v "${PWD}/src/flagd:/app/data" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-flagd-ui"

                    run_svc ad \
                        --memory 300m \
                        -e "AD_PORT=${AD_PORT}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_LOGS_EXPORTER=otlp" \
                        -e "OTEL_SERVICE_NAME=ad" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-ad"

                    run_svc cart \
                        --memory 160m \
                        -e "CART_PORT=${CART_PORT}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "VALKEY_ADDR=${VALKEY_ADDR}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=cart" \
                        -e "ASPNETCORE_URLS=http://*:${CART_PORT}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-cart"

                    run_svc currency \
                        --memory 20m \
                        -e "CURRENCY_PORT=${CURRENCY_PORT}" \
                        -e "VERSION=${IMAGE_VERSION}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES},service.name=currency" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-currency"

                    run_svc email \
                        --memory 100m \
                        -e "APP_ENV=production" \
                        -e "EMAIL_PORT=${EMAIL_PORT}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}/v1/traces" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=email" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-email"

                    run_svc image-provider \
                        --memory 120m \
                        -e "IMAGE_PROVIDER_PORT=${IMAGE_PROVIDER_PORT}" \
                        -e "OTEL_COLLECTOR_HOST=${OTEL_COLLECTOR_HOST}" \
                        -e "OTEL_COLLECTOR_PORT_GRPC=${OTEL_COLLECTOR_PORT_GRPC}" \
                        -e "OTEL_SERVICE_NAME=image-provider" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-image-provider"

                    run_svc payment \
                        --memory 120m \
                        -e "PAYMENT_PORT=${PAYMENT_PORT}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=payment" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-payment"

                    run_svc product-catalog \
                        --memory 20m \
                        -e "PRODUCT_CATALOG_PORT=${PRODUCT_CATALOG_PORT}" \
                        -e "PRODUCT_CATALOG_RELOAD_INTERVAL=${PRODUCT_CATALOG_RELOAD_INTERVAL}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "GOMEMLIMIT=16MiB" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=product-catalog" \
                        -v "${PWD}/src/product-catalog/products:/usr/src/app/products" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-product-catalog"

                    run_svc quote \
                        --memory 40m \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_PHP_AUTOLOAD_ENABLED=true" \
                        -e "QUOTE_PORT=${QUOTE_PORT}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=quote" \
                        -e "OTEL_PHP_INTERNAL_METRICS_ENABLED=true" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-quote"

                    run_svc shipping \
                        --memory 20m \
                        -e "SHIPPING_PORT=${SHIPPING_PORT}" \
                        -e "QUOTE_ADDR=${QUOTE_ADDR}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=shipping" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-shipping"

                    run_svc recommendation \
                        --memory 500m \
                        -e "RECOMMENDATION_PORT=${RECOMMENDATION_PORT}" \
                        -e "PRODUCT_CATALOG_ADDR=${PRODUCT_CATALOG_ADDR}" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "OTEL_PYTHON_LOG_CORRELATION=true" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=recommendation" \
                        -e "PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-recommendation"

                    # Wait for Kafka before starting Kafka consumers/producers
                    for i in $(seq 1 20); do
                        if docker exec kafka nc -z kafka 9092 >/dev/null 2>&1; then
                            echo "Kafka is ready."
                            break
                        fi
                        if [ "$i" -eq 20 ]; then
                            echo "Kafka did not become ready in time."
                            docker logs kafka --tail 30 || true
                            exit 1
                        fi
                        sleep 5
                    done

                    run_svc accounting \
                        --memory 120m \
                        -e "KAFKA_ADDR=${KAFKA_ADDR}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=accounting" \
                        -e "DB_CONNECTION_STRING=Host=postgresql;Username=otelu;Password=otelp;Database=otel" \
                        -e "OTEL_DOTNET_AUTO_TRACES_ENTITYFRAMEWORKCORE_INSTRUMENTATION_ENABLED=false" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-accounting"

                    run_svc fraud-detection \
                        --memory 300m \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "KAFKA_ADDR=${KAFKA_ADDR}" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://${OTEL_COLLECTOR_HOST}:${OTEL_COLLECTOR_PORT_HTTP}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_INSTRUMENTATION_KAFKA_EXPERIMENTAL_SPAN_ATTRIBUTES=true" \
                        -e "OTEL_INSTRUMENTATION_MESSAGING_EXPERIMENTAL_RECEIVE_TELEMETRY_ENABLED=true" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=fraud-detection" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-fraud-detection"

                    run_svc checkout \
                        --memory 20m \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_PORT=${FLAGD_PORT}" \
                        -e "CHECKOUT_PORT=${CHECKOUT_PORT}" \
                        -e "CART_ADDR=${CART_ADDR}" \
                        -e "CURRENCY_ADDR=${CURRENCY_ADDR}" \
                        -e "EMAIL_ADDR=${EMAIL_ADDR}" \
                        -e "PAYMENT_ADDR=${PAYMENT_ADDR}" \
                        -e "PRODUCT_CATALOG_ADDR=${PRODUCT_CATALOG_ADDR}" \
                        -e "SHIPPING_ADDR=${SHIPPING_ADDR}" \
                        -e "KAFKA_ADDR=${KAFKA_ADDR}" \
                        -e "GOMEMLIMIT=16MiB" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=checkout" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-checkout"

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

                    run_svc load-generator \
                        --memory 1500m \
                        -e "LOCUST_WEB_PORT=${LOCUST_WEB_PORT}" \
                        -e "LOCUST_USERS=${LOCUST_USERS}" \
                        -e "LOCUST_HOST=${LOCUST_HOST}" \
                        -e "LOCUST_HEADLESS=${LOCUST_HEADLESS}" \
                        -e "LOCUST_AUTOSTART=${LOCUST_AUTOSTART}" \
                        -e "LOCUST_BROWSER_TRAFFIC_ENABLED=true" \
                        -e "OTEL_EXPORTER_OTLP_ENDPOINT=${OTEL_EXPORTER_OTLP_ENDPOINT}" \
                        -e "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=${OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE}" \
                        -e "OTEL_RESOURCE_ATTRIBUTES=${OTEL_RESOURCE_ATTRIBUTES}" \
                        -e "OTEL_SERVICE_NAME=load-generator" \
                        -e "PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python" \
                        -e "LOCUST_WEB_HOST=0.0.0.0" \
                        -e "FLAGD_HOST=${FLAGD_HOST}" \
                        -e "FLAGD_OFREP_PORT=${FLAGD_OFREP_PORT}" \
                        "${IMAGE_NAME}:${DEMO_VERSION}-load-generator"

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
            echo "All Dockerized services deployed on network opentelemetry-demo. Demo UI: http://${env.DEPLOY_SERVER_HOST}:${env.DEPLOY_HOST_PORT}"
        }
    }
}
