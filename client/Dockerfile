# Stage 1: The Builder Stage
# Purpose: Compile the TypeScript source code into production-ready static assets (HTML/CSS/JS).
FROM node:20-alpine AS builder

# Set the working directory inside the container
WORKDIR /app

# 1. Copy and install dependencies
# We copy package files first to leverage Docker's build cache
COPY package.json package-lock.json ./
RUN npm install

# 2. Copy the entire source code (including vite.config.ts, src/, etc.)
COPY . .

# 3. Build the application
# This runs your "build" script: "tsc -b && vite build"
# The output is placed in the 'dist' folder (Vite default)
RUN npm run build

# --- Stage 2: The Production/Runtime Stage ---
# Purpose: Serve the static files from the build stage using a lightweight Nginx web server.
# This results in a final image that is much smaller and more secure than the Node image.
FROM nginx:alpine AS production

# 4. Copy the built assets
# Copy only the compiled 'dist' folder from the 'builder' stage
COPY --from=builder /app/dist /usr/share/nginx/html

# 5. Expose Port and Start Server
# The standard HTTP port that Nginx runs on
EXPOSE 80

# Command to run Nginx (default in this image)
CMD ["nginx", "-g", "daemon off;"]