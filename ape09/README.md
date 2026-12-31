# APE 09 - Chatwoot en contenedores (Grupo 05)

Dockerfile multi-stage (adaptado de docker/Dockerfile de Chatwoot: se agregan
ENTRYPOINT y CMD) y Docker Compose con Rails, Sidekiq, PostgreSQL y Redis.

## Requisitos
Linux con Docker, Docker Compose y buildx. Recomendado: 8 GB de RAM y 20 GB libres.
La primera construccion sin cache puede tardar mas de 30 minutos.

## Ejecutar (desde la raiz del repositorio, clonado con Git)

    cp .env.example ape09/.env
    cd ape09
    poner() { sed -i "/^$1=/d" .env; echo "$1=$2" >> .env; }
    poner SECRET_KEY_BASE "$(openssl rand -hex 64)"
    poner POSTGRES_PASSWORD "$(openssl rand -hex 24)"
    poner REDIS_PASSWORD "$(openssl rand -hex 24)"
    poner FRONTEND_URL http://localhost:3000
    poner POSTGRES_HOST postgres
    poner POSTGRES_PORT 5432
    poner POSTGRES_DATABASE chatwoot_production
    poner POSTGRES_USERNAME postgres
    poner RAILS_LOG_TO_STDOUT true
    sudo docker compose build rails
    sudo docker compose run --rm rails bundle exec rails db:chatwoot_prepare
    sudo docker compose up -d

Abrir http://localhost:3000. Detener sin borrar datos: sudo docker compose down

## Medir las imagenes (desde la raiz)

    sudo docker build -f ape09/Dockerfile --target pre-builder -t chatwoot-g05:prebuilder .
    sudo docker images | grep chatwoot-g05
