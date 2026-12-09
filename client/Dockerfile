FROM node:20-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# URL del backend vista desde el NAVEGADOR (no el nombre del servicio de Docker)
ARG REACT_APP_API_URL=http://localhost:4000
ENV REACT_APP_API_URL=$REACT_APP_API_URL

# Servidor de desarrollo de CRA escuchando en el puerto 80 DENTRO del contenedor
ENV HOST=0.0.0.0
ENV PORT=80
# Evita que el servidor se cierre solo al no haber terminal (stdin) en Docker
ENV CI=true
# Sin esto, entrar por IP en vez de localhost da "Invalid Host header" (el package.json tiene "proxy")
ENV DANGEROUSLY_DISABLE_HOST_CHECK=true

EXPOSE 80
CMD ["npm", "start"]