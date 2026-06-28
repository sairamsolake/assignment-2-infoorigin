# Use official Nginx image as base
FROM nginx:alpine

# Set working directory
WORKDIR /usr/share/nginx/html

# Remove default nginx static content
RUN rm -rf ./*

# Copy application files
COPY app/ .

# Expose port 80
EXPOSE 80

# Start Nginx (default CMD from base image)
CMD ["nginx", "-g", "daemon off;"]
