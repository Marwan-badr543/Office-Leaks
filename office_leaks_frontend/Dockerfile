# Use Node.js 24 slim (Debian Bookworm)
FROM node:24-bookworm-slim

# Set the working directory inside the container
WORKDIR /app

# Copy package.json and package-lock.json first so Docker caches `npm ci`
COPY package.json package-lock.json* ./

# Install exact dependencies
RUN npm ci

# Copy the rest of the frontend source code
COPY . .

# Document that Vite dev server listens on port 5173
EXPOSE 5173

# Start Vite dev server bound to 0.0.0.0 so it is reachable from your host browser
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
