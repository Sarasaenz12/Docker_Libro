# Etapa 1: Construcción
FROM gradle:8.5-jdk17 AS build
WORKDIR /app

# Copiar archivos necesarios
COPY build.gradle .
COPY src ./src

# Compilar solo el JAR de la aplicación
RUN gradle bootJar --no-daemon

# Etapa 2: Ejecución
FROM eclipse-temurin:17-jre
WORKDIR /app

# Copiar el JAR compilado
COPY --from=build /app/build/libs/*.jar app.jar

# Puerto
EXPOSE 8080

# Ejecutar

ENTRYPOINT ["java", "-jar", "app.jar"]
