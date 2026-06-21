FROM php:8.2-cli
COPY . /app
WORKDIR /app
EXPOSE 10000
CMD ["sh", "-c", "php -S 0.0.0.0:${PORT:-10000} router.php"]
