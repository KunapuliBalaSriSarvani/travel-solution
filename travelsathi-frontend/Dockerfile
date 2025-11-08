# Stage 1: Build stage (Node.js for React/Vite)
FROM node:18 AS build-stage
WORKDIR /app
 
# Copy local package files and source code
COPY package*.json ./
COPY . .
 
RUN npm install
RUN npm run build
 
# Stage 2: Runtime stage (Tomcat for serving)
FROM tomcat:9-jdk17
 
# Remove default apps
RUN rm -rf /usr/local/tomcat/webapps/*
 
# Copy React build output into Tomcat webapps (ROOT context for base path access)
COPY --from=build-stage /app/dist /usr/local/tomcat/webapps/ROOT
 
EXPOSE 8080 
# Tomcat runs on 8080 by default.
CMD ["catalina.sh", "run"]