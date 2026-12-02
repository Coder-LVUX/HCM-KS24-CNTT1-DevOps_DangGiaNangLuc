# Giai đoạn 1: Build jar bằng JDK 17 + Gradle wrapper
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build
COPY gradlew .
COPY gradle gradle
COPY build.gradle settings.gradle ./
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew
COPY src src
RUN ./gradlew bootJar --no-daemon

# Giai đoạn 2: Runtime chỉ có JRE 17, chạy bằng user shop
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=builder /build/build/libs/shoplite.jar /app/shoplite.jar
RUN chown -R shop:shop /app
USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
