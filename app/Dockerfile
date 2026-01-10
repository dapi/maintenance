FROM nginx:alpine

# Build arguments для кастомизации контактов
ARG SUPPORT_EMAIL=support@kiiiosk.store
ARG SUPPORT_TELEGRAM=https://t.me/kiiiosk_support_ru

# Копируем страницу maintenance
COPY index.html /usr/share/nginx/html/index.html.template

# Заменяем placeholder'ы на реальные значения
RUN sed -e "s|__SUPPORT_EMAIL__|${SUPPORT_EMAIL}|g" \
        -e "s|__SUPPORT_TELEGRAM__|${SUPPORT_TELEGRAM}|g" \
        /usr/share/nginx/html/index.html.template > /usr/share/nginx/html/index.html && \
    rm /usr/share/nginx/html/index.html.template

# Создаём кастомную конфигурацию nginx для всех статусных кодов
RUN echo 'server { \
    listen 8080; \
    server_name _; \
    root /usr/share/nginx/html; \
    \
    location / { \
        try_files $uri $uri/ /index.html; \
    } \
    \
    # Отдаём index.html для всех ошибок \
    error_page 404 503 /index.html; \
    location = /index.html { \
        internal; \
    } \
}' > /etc/nginx/conf.d/default.conf

EXPOSE 8080

# Health check endpoint
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --quiet --tries=1 --spider http://localhost:8080/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
