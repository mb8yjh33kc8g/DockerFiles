## Build

# einfach
docker build -t alpine-symfony:3.25.0 .

# multiarch
docker buildx create --name multiarch --use
docker run --privileged --rm tonistiigi/binfmt --install all
docker buildx build --platform linux/amd64,linux/arm64 \
    -t dein-registry/symfony-app:3.25 --push .

## Start

docker volume create symfony-code
docker volume create symfony-var
docker volume create symfony-uploads

docker run -d --name symfony-app -p 80:8080 \
    -e APACHE_SERVER_NAME=app.example.com \
    -e APACHE_SERVER_ADMIN=webmaster@example.com \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    -v symfony-code:/app \
    -v symfony-var:/app/var \
    -v symfony-uploads:/app/public/uploads \
    alpine-symfony:3.25.0
    

docker run \
    -d
    --name symfony-app
    -p 80:8080
    -e APP_ENV=dev
    -e APACHE_SERVER_NAME=app.example.com
    -e APACHE_SERVER_ADMIN=webmaster@example.com
    --read-only
    --tmpfs /tmp:rw,noexec,nosuid,size=64m
    -v symfony-code:/app
    -v symfony-home:/home/symfony
    alpine-symfony:3.25.0

# Manage
docker exec -it symfony-app bash


