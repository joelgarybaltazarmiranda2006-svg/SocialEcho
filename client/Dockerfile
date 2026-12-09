FROM node:20-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm pkg set proxy=http://backend:4000

ARG REACT_APP_API_URL=http://localhost:4000
ENV REACT_APP_API_URL=$REACT_APP_API_URL

ENV HOST=0.0.0.0
ENV PORT=80
ENV CI=true
ENV DANGEROUSLY_DISABLE_HOST_CHECK=true

EXPOSE 80
CMD ["npm", "start"]