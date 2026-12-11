FROM node:22-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
RUN chown -R node:node /usr/src/app
USER node
EXPOSE 8080
CMD ["npm", "run", "prod"]