FROM node:16 AS build
WORKDIR /app
COPY crud-application/package*.json ./
RUN npm install
COPY crud-application/ .
RUN npm run build -- --configuration production

FROM nginx:alpine
COPY --from=build /app/dist/*/ /usr/share/nginx/html/
RUN printf 'server {\n  listen 80;\n  root /usr/share/nginx/html;\n  index index.html;\n  location / {\n    try_files $uri $uri/ /index.html;\n  }\n}\n' > /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]