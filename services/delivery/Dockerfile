# Build context: services/delivery
FROM golang:1.27.5-alpine@sha256:0b07b382df676c9676f48b3a675e0bf1b7fdd9b99d359351f2358fe9244d6eeb AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY *.go ./
COPY static ./static
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/delivery .

FROM gcr.io/distroless/static-debian12:nonroot@sha256:afa5c872c891853ca7fcf1f12c3edb23f7eeef36189728842dd51042ff57f7ab
COPY --from=build /out/delivery /delivery

ENV PORT=8084 \
    OTEL_SERVICE_NAME=grots-delivery

EXPOSE 8084
USER nonroot:nonroot
ENTRYPOINT ["/delivery"]
