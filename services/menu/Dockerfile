FROM node:26.14.0-slim@sha256:0266f6c9d930c7e62881a56f737231ea23fc02b0e96703da0784a09032f71389 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:26.14.0-slim@sha256:0266f6c9d930c7e62881a56f737231ea23fc02b0e96703da0784a09032f71389
WORKDIR /app
ENV NODE_ENV=production \
    PORT=8081 \
    OTEL_SERVICE_NAME=grots-menu \
    OTEL_SEMCONV_STABILITY_OPT_IN=http
COPY --from=deps /app/node_modules ./node_modules
COPY package.json instrumentation.js ./
COPY src ./src
COPY public ./public
USER node
EXPOSE 8081
CMD ["node", "--import", "./instrumentation.js", "src/server.js"]
