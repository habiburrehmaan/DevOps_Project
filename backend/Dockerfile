# Stage 1: Build Stage (Compiles TypeScript to JavaScript)
FROM node:18-alpine AS builder
WORKDIR /app

# Copy dependency manifests first to leverage Docker caching layers
COPY package*.json ./
RUN npm ci

# Copy the rest of the backend source files
COPY . .

# Compile TypeScript files into the dist/ directory
RUN npm run build

# Stage 2: Production Stage (Creates the lightweight runner container)
FROM node:18-alpine
WORKDIR /app

# Install ONLY production dependencies to keep the image minimal and secure
COPY package*.json ./
RUN npm ci --only-production

# Copy the compiled files from the builder stage
COPY --from-builder /app/dist ./dist

# Align execution port with lab requirements
EXPOSE 3001

# Run the compiled server.js file from the dist directory
CMD ["node", "dist/server.js"]