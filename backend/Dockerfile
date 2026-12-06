# Build the Spring Boot API with the project's Java 21 target.
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /workspace

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
COPY src/ src/
RUN chmod +x mvnw && ./mvnw -B -DskipTests package

# Keep the runtime image small and run as an unprivileged user.
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN groupadd --system manabihub && useradd --system --gid manabihub --home-dir /app manabihub
COPY --from=build /workspace/target/manabihub-0.0.1-SNAPSHOT.jar /app/app.jar
USER manabihub
EXPOSE 10000
ENV PORT=10000
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70.0 -XX:+UseContainerSupport"
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
