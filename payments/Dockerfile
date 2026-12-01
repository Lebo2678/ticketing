FROM node:20-alpine

WORKDIR /app
COPY common ./common
RUN cd common && npm ci && npm run build
COPY payments/package.json payments/package-lock.json ./payments/
RUN cd payments && npm ci --omit=dev
COPY payments ./payments
WORKDIR /app/payments

CMD ["npm", "start"]
