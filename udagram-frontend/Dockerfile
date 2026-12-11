### Build
FROM node:22-alpine AS ionic
WORKDIR /usr/src/app
RUN npm install -g @ionic/cli
COPY package*.json ./
RUN npm ci
COPY . .
ENV NODE_OPTIONS=--openssl-legacy-provider
RUN ionic build

### Run
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=ionic /usr/src/app/www /usr/share/nginx/html