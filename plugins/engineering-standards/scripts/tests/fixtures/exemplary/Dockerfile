FROM dhi.io/golang:1.27.5-dev@sha256:fd55930bc912d95b622025d9b92fd194423fd4dcd41fe19c76cf23d1b8510313 AS build
WORKDIR /src
COPY . .
RUN go build -o /app ./cmd/app

FROM dhi.io/static:20250101@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
COPY --from=build /app /app
ENTRYPOINT ["/app"]
