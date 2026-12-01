FROM node:20-alpine

WORKDIR /app
COPY common ./common
RUN cd common && npm ci && npm run build
COPY auth/package.json auth/package-lock.json ./auth/
RUN cd auth && npm ci --omit=dev
COPY auth ./auth
WORKDIR /app/auth

CMD ["npm", "start"]
