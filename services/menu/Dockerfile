FROM node:26.15.1-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:26.15.1-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e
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
