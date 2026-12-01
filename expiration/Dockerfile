FROM node:20-alpine

WORKDIR /app
COPY common ./common
RUN cd common && npm ci && npm run build
COPY expiration/package.json expiration/package-lock.json ./expiration/
RUN cd expiration && npm ci --omit=dev
COPY expiration ./expiration
WORKDIR /app/expiration

CMD ["npm", "start"]
