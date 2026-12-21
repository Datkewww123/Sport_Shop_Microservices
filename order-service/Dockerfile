FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY --chown=node:node . .
RUN mkdir -p logs && chown node:node logs

USER node

EXPOSE 3003

CMD ["node", "server.js"]
