# Use lightweight Node.js base image
FROM node:18-alpine

# Create and set working directory
WORKDIR /usr/src/app

# Copy package.json first (for caching layers)
COPY package*.json ./

# Install dependencies
RUN npm install --only=production

# Copy app source code
COPY . .

# Expose application port
EXPOSE 3000

# Run app as non-root user
USER node

# Start the application
CMD ["npm", "start"]
