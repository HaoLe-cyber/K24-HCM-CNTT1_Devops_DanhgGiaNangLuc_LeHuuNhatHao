# Giai đoạn build: dùng image có Gradle và JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle --no-daemon dependencies || true
COPY src ./src
RUN gradle --no-daemon bootJar

# Giai đoạn chạy: chỉ có JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=build --chown=shop:shop /src/build/libs/shoplite.jar ./shoplite.jar
USER shop
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
