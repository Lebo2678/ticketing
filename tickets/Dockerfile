FROM node:20-alpine

WORKDIR /app
COPY common ./common
RUN cd common && npm ci && npm run build
COPY tickets/package.json tickets/package-lock.json ./tickets/
RUN cd tickets && npm ci --omit=dev
COPY tickets ./tickets
WORKDIR /app/tickets

CMD ["npm", "start"]
