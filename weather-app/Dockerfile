FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-bookworm-slim AS runtime

ENV NODE_ENV=production HOST=0.0.0.0 PORT=3000

WORKDIR /app
COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/build ./build

RUN mkdir /data && chown node:node /data
WORKDIR /data
USER node

EXPOSE 3000
CMD ["node", "/app/build"]
