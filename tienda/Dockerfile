# Usamos una imagen oficial de PHP con Apache
FROM php:8.1-apache

# Instalamos la extensión mysqli para conectarnos a la base de datos
RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli

# Copiamos todo tu proyecto al contenedor
COPY . /var/www/html/

# Exponemos el puerto 80
EXPOSE 80