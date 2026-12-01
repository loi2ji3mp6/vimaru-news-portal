FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY src ./src
COPY data ./data

ENV NODE_ENV=production
ENV DATA_DIR=/app/data
EXPOSE 4000

RUN chown -R node:node /app/data
USER node

CMD ["npm", "start"]
