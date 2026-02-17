# Docker Commands

## Download and execute the latest releases

```bash
wget https://github.com/DigitaleGesellschaft/Datenauskunftsbegehren/releases/latest/download/dist.zip
unzip dist.zip
mv dist/* .
rm dist/ -r
wget https://github.com/DigitaleGesellschaft/Datenauskunftsbegehren-Data/releases/latest/download/data.json
docker run --rm -v "$(pwd)":/usr/share/nginx/html:ro -p 8080:80 nginx
# Access the webpage running under localhost:8080
```

## Run Playwright tests locally

Dockerfile
```
FROM node:20-bookworm

WORKDIR /app

# Install Playwright browsers and dependencies
RUN npx -y playwright@1.57.0 install --with-deps

# Install Python for simple HTTP server
RUN apt-get update && apt-get install -y python3 && rm -rf /var/lib/apt/lists/*

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Set environment variables
ENV CI=true
ENV BASE_URL=http://localhost:5173

# Create startup script
RUN echo '#!/bin/bash\n\
cd dist && python3 -m http.server 5173 > /dev/null 2>&1 &\n\
sleep 2\n\
cd /app && npm test\n\
kill %1 2>/dev/null || true\n\
' > /entrypoint.sh && chmod +x /entrypoint.sh

# Run tests with built-in server
CMD ["/entrypoint.sh"]
```

Build and execute
```
docker build -t dab-tests -f Dockerfile.test .

docker run --rm \
-v ./playwright-report:/app/playwright-report \
-v ./test-results:/app/test-results \
dab-tests
```