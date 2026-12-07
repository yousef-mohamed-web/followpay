FROM php:8.3-apache

RUN docker-php-ext-install pdo_mysql \
    && a2enmod rewrite headers

COPY .security/apache-followpay.conf /etc/apache2/sites-available/000-default.conf
WORKDIR /var/www/html
COPY followpay/ /var/www/html/followpay/

RUN chown -R www-data:www-data /var/www/html/followpay/storage \
    && find /var/www/html/followpay -type d -exec chmod 755 {} \; \
    && find /var/www/html/followpay -type f -exec chmod 644 {} \;

EXPOSE 80
