Node.js

# STAGE 1: BUILD

# Use Node.js 22 with lightweight Alpine Linux
# Name this stage "builder"
FROM node:22-alpine AS builder

# Set /app as the working directory
WORKDIR /app

# Copy package.json and package-lock.json into /app
COPY package*.json ./

# Install all dependencies, including dev dependencies
RUN npm ci

# Copy application source code into /app
COPY . .

# Execute build script from package.json
# Generates dist/ folder (if configured in the project)
RUN npm run build


# STAGE 2: PRODUCTION

# Start a fresh Node.js image for production
FROM node:22-alpine

# Set working directory
WORKDIR /app

# Set environment to production
ENV NODE_ENV=production

# Copy dependency configuration files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --omit=dev

# Copy generated dist folder from builder stage
COPY --from=builder /app/dist ./dist

# Run application as non-root node user
USER node

# Document application port 3000
EXPOSE 3000

# Start Node.js application when container runs
CMD ["node", "dist/server.js"]

----------------------------------------------------------
React

# STAGE 1: BUILD

# Use Node.js 22 Alpine to build React application
# Name this stage "builder"
FROM node:22-alpine AS builder

# Set /app as working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install React application dependencies
RUN npm ci

# Copy React source code into /app
COPY . .

# Execute React production build
# Vite generates dist/ containing HTML, CSS and JS
RUN npm run build


# STAGE 2: PRODUCTION

# Use lightweight Nginx to serve React static files
FROM nginx:stable-alpine

# Copy generated React files from builder stage
# /usr/share/nginx/html is the default Nginx web root
COPY --from=builder /app/dist /usr/share/nginx/html

# Document HTTP port 80
EXPOSE 80

# Start Nginx in foreground
# daemon off keeps Nginx running as the main process
CMD ["nginx", "-g", "daemon off;"]

-------------------------------------------------------------------------
Java


# STAGE 1: BUILD

# Use Maven 3.9 with Java 21 JDK
# Name this stage "builder"
FROM maven:3.9-eclipse-temurin-21 AS builder

# Set /app as working directory
WORKDIR /app

# Copy Maven configuration file into /app
COPY pom.xml .

# Resolve and download Maven dependencies
# -B enables batch mode
RUN mvn dependency:go-offline -B

# Copy Java source code into /app/src
COPY src ./src

# Clean previous build files and package application
# -DskipTests skips running tests
# Generates target/ folder containing the JAR
RUN mvn clean package -DskipTests


# STAGE 2: PRODUCTION

# Use Java 21 JRE to run the application
# Maven and JDK build tools are not required
FROM eclipse-temurin:21-jre

# Set working directory
WORKDIR /app

# Copy generated JAR from builder stage
# Rename the copied JAR to app.jar
COPY --from=builder /app/target/*.jar app.jar

# Document Spring Boot application port 8080
EXPOSE 8080

# Execute Spring Boot JAR when container starts
ENTRYPOINT ["java", "-jar", "app.jar"]



----------------------------------------------