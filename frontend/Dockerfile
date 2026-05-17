# Stage 1: Build the React application
FROM node:18-alpine AS build
WORKDIR /app

# Copy dependency manifests
COPY package*.json ./
RUN npm ci

# Copy the frontend application code
COPY . .

# Inject the backend URL dynamically as a build argument
ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL

# Build the optimized static assets into the build/ folder
RUN npm run build

# Stage 2: Serve assets using Nginx
FROM nginx:alpine

# Copy the compiled React assets from the build stage into Nginx's hosting directory
COPY --from-build /app/build /usr/share/nginx/html

# Replace the default Nginx configuration with our custom configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose HTTP web service port
EXPOSE 80

# Start Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]