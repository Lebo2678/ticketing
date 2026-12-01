FROM node:20-alpine

WORKDIR /app
COPY common ./common
RUN cd common && npm ci && npm run build
COPY orders/package.json orders/package-lock.json ./orders/
RUN cd orders && npm ci --omit=dev
COPY orders ./orders
WORKDIR /app/orders

CMD ["npm", "start"]
