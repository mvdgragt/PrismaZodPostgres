# server/Dockerfile

# No ARG DATABASE_URL needed anymore!

FROM node:20-alpine AS builder

WORKDIR /usr/src/app

# 1. Copy dependency files and install
COPY package.json package-lock.json ./
RUN npm install

# 2. Copy the full source code (includes prisma/schema.prisma)
COPY . .

# 💡 REMOVED: RUN DATABASE_URL=$DATABASE_URL npx prisma generate

# 3. Runtime Configuration
EXPOSE 3000

# 4. Command to run the application
# We use 'sh -c' to run both commands sequentially:
# 1. Generate the client (now runs with the correct runtime ENV var)
# 2. Start the dev server
CMD ["sh", "-c", "npm run db:generate && npm run dev"]