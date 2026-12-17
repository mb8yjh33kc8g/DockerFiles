# syntax=docker/dockerfile:1

# ── Integritätsprüfung 1: Basis-Image per SHA-256-Digest gepinnt ──
# Digest ermitteln mit: docker buildx imagetools inspect alpine:3.25.0
FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

ARG COMPOSER_VERSION=2.11.4
ARG COMPOSER_SHA256=564e8ef1c09f08d3e3244b652e61379ee5153a8ea014debce0490ac9f81ec8de
ARG SYMFONY_CLI_VERSION=v5.23.0
ARG TARGETARCH=arm64
ARG SYMFONY_CLI_ASSET=symfony-cli_linux_${TARGETARCH}.tar.gz
# Offizielle SHA-256 aus dem GitHub-Release v5.23.0 (pro Architektur)
ARG SYMFONY_CLI_SHA256_AMD64=c6680aa22d1e15b4f742fd95b4e6af3e28d3e611d364b4bba3ec24dbfa6f3d0c
ARG SYMFONY_CLI_SHA256_ARM64=ab97404531df3f12f79e9d7e87c266b4bfcca323f7592773b2e7fcc48fe0e3f5

# ── Alpine-Pakete (apk prüft APKINDEX per GPG automatisch) ──
RUN apk add --no-cache \
        bash \
        apache2 \
        apache2-proxy \
        php85 \
        php85-apache2 \
        php85-phar \
        php85-iconv \
        php85-mbstring \
        php85-openssl \
        php85-ctype \
        php85-tokenizer \
        php85-xml \
        php85-xmlwriter \
        php85-simplexml \
        php85-dom \
        php85-fileinfo \
        php85-session \
        php85-curl \
        php85-intl \
        php85-pdo \
        php85-pdo_mysql \
        php85-pdo_pgsql \
        php85-pdo_sqlite \
        php85-pecl-apcu \
        php85-zip \
        php85-gd \
        git \
        curl \
    && grep -q 'application/x-httpd-php' /etc/apache2/conf.d/php85-module.conf

# PHP-Konfiguration für Symfony (Produktivbetrieb)
RUN cat > /etc/php85/conf.d/99-symfony.ini <<'EOF'
memory_limit = 512M
max_execution_time = 60
date.timezone = Europe/Berlin
expose_php = Off
opcache.enable = 1
opcache.memory_consumption = 256
opcache.interned_strings_buffer = 32
opcache.max_accelerated_files = 20000
opcache.validate_timestamps = 0
opcache.save_comments = 1
realpath_cache_size = 4096K
realpath_cache_ttl = 600
session.use_strict_mode = 1
session.cookie_httponly = 1
EOF

# ── Integritätsprüfung 2: Composer-Phar gegen gepinnte SHA-256 prüfen ──
RUN curl -fsSL "https://getcomposer.org/download/${COMPOSER_VERSION}/composer.phar" -o /usr/local/bin/composer \
    && echo "${COMPOSER_SHA256}  /usr/local/bin/composer" | sha256sum -c - \
    && chmod 0755 /usr/local/bin/composer

# ── Integritätsprüfung 3: Symfony CLI gegen gepinnte SHA-256 prüfen ──
RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) SYMFONY_CLI_SHA256="${SYMFONY_CLI_SHA256_AMD64}" ;; \
        arm64) SYMFONY_CLI_SHA256="${SYMFONY_CLI_SHA256_ARM64}" ;; \
        *) echo "Nicht unterstützte Architektur: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    curl -fsSL "https://github.com/symfony-cli/symfony-cli/releases/download/${SYMFONY_CLI_VERSION}/${SYMFONY_CLI_ASSET}" -o /tmp/${SYMFONY_CLI_ASSET}; \
    echo "${SYMFONY_CLI_SHA256}  /tmp/${SYMFONY_CLI_ASSET}" | sha256sum -c -; \
    tar -xzf /tmp/${SYMFONY_CLI_ASSET} -C /usr/local/bin symfony; \
    chmod 0755 /usr/local/bin/symfony; \
    rm -f /tmp/${SYMFONY_CLI_ASSET}; \
    symfony version

# Apache konfigurieren: DocumentRoot, Port, User, ENV-basierte ServerName/ServerAdmin,
# Logs auf stdout/stderr (docker logs). PidFile liegt in conf.d/mpm.conf.
# ServerRoot bleibt auf Alpine-Default (/var/www), weil LoadModule-Pfade relativ zum ServerRoot aufgelöst werden.
RUN sed -i \
        -e 's#^[[:space:]]*DocumentRoot .*#DocumentRoot "/app/symfony/public"#' \
        -e 's#^[[:space:]]*<Directory "/var/www/localhost/htdocs">#<Directory "/app/symfony/public">#' \
        -e 's/^Listen 80$/Listen 8080/' \
        -e 's/^User apache$/User symfony/' \
        -e 's/^Group apache$/Group symfony/' \
        -e 's#^[[:space:]]*ServerName .*#ServerName ${APACHE_SERVER_NAME}#' \
        -e 's|^[[:space:]]*#ServerName.*|ServerName ${APACHE_SERVER_NAME}|' \
        -e 's#^[[:space:]]*ServerAdmin .*#ServerAdmin ${APACHE_SERVER_ADMIN}#' \
        -e 's|^[[:space:]]*#ServerAdmin.*|ServerAdmin ${APACHE_SERVER_ADMIN}|' \
        -e 's#^[[:space:]]*Mutex .*#Mutex file:/tmp/apache2-locks default#' \
        -e 's#^[[:space:]]*ErrorLog.*#ErrorLog /dev/stderr#' \
        -e 's#^[[:space:]]*CustomLog.*#CustomLog /dev/stdout common#' \
        /etc/apache2/httpd.conf \
    && sed -i \
        -e 's#^[[:space:]]*PidFile .*#PidFile /tmp/apache2.pid#' \
        /etc/apache2/conf.d/mpm.conf

# Non-Root-User
RUN addgroup -S symfony && adduser -S symfony -G symfony

# ── Entrypoint: legt bei leerem Volume ein Symfony-LTS-Webapp-Projekt an ──
RUN cat > /usr/local/bin/docker-entrypoint.sh <<'EOF' \
    && chmod 0755 /usr/local/bin/docker-entrypoint.sh
#!/bin/sh
set -e

mkdir -p /tmp/apache2-locks
mkdir -p /app/symfony
cd /app/symfony

# Leeres Volume? Dann neues Symfony-LTS-Webapp-Projekt anlegen
if [ -z "$(ls -A /app/symfony 2>/dev/null)" ]; then
    echo "Leeres Volume erkannt: lege Symfony LTS 7.4 Webapp-Projekt an..."
    composer create-project "symfony/skeleton:7.4.*" . --no-interaction --no-scripts
    composer require webapp --no-interaction --no-scripts
fi

# Dependencies installieren, falls vendor/ fehlt
if [ -f composer.json ] && [ ! -f vendor/autoload.php ]; then
    composer install --no-interaction --optimize-autoloader --no-dev
fi

# Symfony-Cache aufwärmen
if [ -f bin/console ]; then
    php85 bin/console cache:clear --env=prod || true
fi

# Docroot erstellen, wenn es nicht existiert
mkdir -p /app/symfony/public

exec "$@"
EOF

# Verzeichnis /app werden zur Laufzeit gemountet
RUN mkdir -p /app \
    && chown -R symfony:symfony /app 

WORKDIR /app

ENV APACHE_SERVER_NAME=www.example.com \
    APACHE_SERVER_ADMIN=admin@example.com \
    APACHE_RUN_USER=symfony \
    APACHE_RUN_GROUP=symfony \
    APACHE_PID_FILE=/tmp/apache2.pid \
    APACHE_RUN_DIR=/tmp \
    APACHE_LOCK_DIR=/tmp

# Zustandsbehaftete Pfade (benannte Volumes; ohne expliziten Mount anonyme Volumes)
VOLUME ["/app", "/home/symfony"]

USER symfony

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
CMD ["httpd", "-D", "FOREGROUND"]

