FROM node:18

WORKDIR /app/crud-application

# Copiamos las dependencias desde la subcarpeta crud-application
COPY crud-application/package*.json ./

RUN npm install

# Copiamos todo el código fuente de crud-application
COPY crud-application/ .

EXPOSE 4200

# Arrancamos Angular escuchando en todas las interfaces de red del contenedor
CMD ["npm", "start", "--", "--host", "0.0.0.0"]