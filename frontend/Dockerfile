# 1. Use the official Node.js image
FROM node:22-alpine

# 2. Create and set the working directory
WORKDIR /app

# 3. Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# 4. Copy the rest of your application code
COPY . .

# 5. Expose the port your Vite app runs on (e.g., 3000)
EXPOSE 5173

# 6. Command to run your application
CMD ["npm", "run", "dev"]
