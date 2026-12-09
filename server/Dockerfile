# ---------- Etapa 1: dependencias (imagen completa: trae las herramientas para compilar bcrypt si hiciera falta) ----------
FROM node:20-bookworm AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# ---------- Etapa 2: runtime liviano ----------
FROM node:20-bookworm-slim
ENV NODE_ENV=production
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# El backend guarda avatares y archivos en ./assets (multer, disco). Se crea con dueño "node"
# para que el volumen nombrado herede los permisos correctos.
RUN mkdir -p assets/userFiles assets/userAvatars && chown -R node:node assets

USER node
EXPOSE 4000
CMD ["node", "app.js"]