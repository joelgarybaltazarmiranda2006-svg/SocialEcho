FROM node:20-bookworm AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:20-bookworm-slim
ENV NODE_ENV=production
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .


RUN mkdir -p assets/userFiles assets/userAvatars && chown -R node:node assets

USER node
EXPOSE 4000
CMD ["node", "app.js"]