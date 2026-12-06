# ETAPA 1: Compilar la aplicación con Maven
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app

# Copiamos todo
COPY . .

# Nos movemos a donde está realmente el pom.xml
WORKDIR /app/crud-application
RUN mvn clean package -DskipTests

# ETAPA 2: Ejecutar la aplicación con Java 17
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Copiamos el JAR generado
COPY --from=build /app/crud-application/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]