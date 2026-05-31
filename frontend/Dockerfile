# Imagen base de Nginx
FROM nginx:alpine

# Copiar archivos del sitio
COPY index.html /usr/share/nginx/html/index.html

# Copiar configuración de Nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponer puerto 80
EXPOSE 80