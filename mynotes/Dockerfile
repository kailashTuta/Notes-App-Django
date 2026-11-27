FROM node:22-bookworm-slim

WORKDIR /app
COPY package.json package-lock.json ./
RUN chown node:node /app
USER node

RUN npm ci
COPY --chown=node:node . .

EXPOSE 3000

CMD ["npm", "start"]
