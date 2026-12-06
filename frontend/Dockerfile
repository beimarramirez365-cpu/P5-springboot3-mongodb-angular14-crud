FROM node:16 AS build
WORKDIR /app
COPY frontend/crud-application/package*.json ./
RUN npm install
COPY frontend/crud-application/ .
RUN npm run build -- --configuration production

FROM nginx:alpine
COPY --from=build /app/dist/* /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]