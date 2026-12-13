FROM php:8.6-cli

RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip libonig-dev \
    && docker-php-ext-install mbstring \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN --mount=type=bind,from=ghcr.io/php/pie:bin,source=/pie,target=/usr/local/bin/pie \
    pie install --no-cache xdebug/xdebug:3.6.0alpha1

COPY .docker/app/xdebug.ini /usr/local/etc/php/conf.d/xdebug-settings.ini

WORKDIR /var/www/html