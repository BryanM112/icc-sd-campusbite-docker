FROM nginxinc/nginx-unprivileged:1.28.0-alpine

COPY --chown=101:101 web/nginx.conf /etc/nginx/templates/default.conf.template

COPY --chown=101:101 web/index.html /usr/share/nginx/html/
COPY --chown=101:101 web/app.js /usr/share/nginx/html/
COPY --chown=101:101 web/estilos.css /usr/share/nginx/html/

USER 101

EXPOSE 8080