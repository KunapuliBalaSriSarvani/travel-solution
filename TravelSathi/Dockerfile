# Stage 1: Build stage with Maven and Java 21
FROM maven:3.9.6-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run with Tomcat
FROM tomcat:9.0-jdk17-temurin

# Remove default apps
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy backend WAR file from the build stage
COPY --from=build /app/target/*.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8081 

# CRITICAL: Set the Tomcat server port to 8081 via environment variable before running
CMD ["/bin/sh", "-c", "echo 'export CATALINA_OPTS=\"-Dserver.port=8081\"' > /usr/local/tomcat/bin/setenv.sh && catalina.sh run"]