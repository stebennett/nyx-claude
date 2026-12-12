FROM dhi.io/golang:1.27.5-dev@sha256:7f1c304b58c41aa3264ac7c0ddb4fea0f656b732e2ae9a3857d4bc68b1aa0e8a AS build
WORKDIR /src
COPY . .
RUN go build -o /app ./cmd/app

FROM dhi.io/static:20250101@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
COPY --from=build /app /app
ENTRYPOINT ["/app"]
