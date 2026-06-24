FROM node:24-alpine
ENV COREPACK_HOME=/var/cache/corepack
RUN corepack enable && corepack prepare pnpm@10.0.0 --activate
WORKDIR /src
COPY package.json pnpm-lock.yaml* ./
RUN pnpm install --frozen-lockfile
COPY . .
EXPOSE 3000
CMD ["pnpm", "run", "dev"]
