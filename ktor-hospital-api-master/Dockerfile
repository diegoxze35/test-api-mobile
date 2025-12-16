# Etapa 1: Construcción (Build)
# Usamos una imagen con JDK 17 o 21 (según tu configuración de Gradle/Kotlin)
FROM gradle:8.5-jdk21-jammy AS build

# Establecemos el directorio de trabajo
WORKDIR /home/gradle/project

# Copiamos los archivos de configuración de Gradle para aprovechar el caché de Docker
COPY build.gradle.kts settings.gradle.kts gradle.properties ./
# Copiamos la carpeta gradle para el wrapper (si se usa)
COPY gradle ./gradle

# Copiamos el código fuente
COPY src ./src

# Construimos la aplicación creando una distribución instalable
# --no-daemon ahorra memoria en entornos CI/CD
RUN gradle installDist --no-daemon

# Etapa 2: Ejecución (Runtime)
# Usamos una imagen JRE ligera, ya que no necesitamos compilar en producción
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

# Definimos las variables de entorno necesarias por defecto (pueden sobreescribirse)
ENV PORT=8080

# Copiamos la aplicación compilada desde la etapa anterior
# El nombre "hospital-api" viene de tu settings.gradle.kts
COPY --from=build /home/gradle/project/build/install/hospital-api .

# Exponemos el puerto definido en application.conf
EXPOSE 8080

# Comando de inicio.
# El script se encuentra en bin/ y tiene el nombre del proyecto
ENTRYPOINT ["./bin/hospital-api"]
