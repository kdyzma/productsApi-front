FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm install --omit=dev
RUN chown -R node:0 /app && chmod -R g+rwX /app
USER node
EXPOSE 8080
CMD ["npm", "run", "start"]