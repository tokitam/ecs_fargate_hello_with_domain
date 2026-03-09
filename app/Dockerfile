FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    php-cli \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html
COPY index.php .

EXPOSE 80
CMD ["php", "-S", "0.0.0.0:80", "-t", "/var/www/html"]
