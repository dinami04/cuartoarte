FROM node:22

WORKDIR /app

RUN npm install -g pnpm

COPY . .

RUN pnpm install
RUN pnpm run build

EXPOSE 8080

CMD ["pnpm","run","start"]