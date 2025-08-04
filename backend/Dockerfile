FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies and update lockfile
RUN npm install

# Copy source code
COPY . .

# Build TypeScript if needed
RUN npm run build || echo "No build script found"

# Create uploads directory
RUN mkdir -p uploads/contact_images uploads/profile_pictures uploads/default

# Expose correct port (changed from 8080 to 8000)
EXPOSE 8000

# Set environment
ENV NODE_ENV=production

# Start the application
CMD ["npm", "start"]