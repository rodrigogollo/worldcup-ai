FROM node:24-alpine
ENV COREPACK_HOME=/var/cache/corepack
RUN corepack enable && corepack prepare pnpm@10.0.0 --activate
WORKDIR /app
COPY package.json pnpm-lock.yaml* ./
RUN pnpm install --frozen-lockfile
COPY . . 
EXPOSE 3001
CMD ["pnpm", "run", "dev"]
