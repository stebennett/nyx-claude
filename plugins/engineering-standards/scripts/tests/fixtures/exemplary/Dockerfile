FROM dhi.io/golang:1.27.5-dev@sha256:066653abb779d33fe2910e0e9694c1c55b0964dc4538d075dfe31c6c73f25b9b AS build
WORKDIR /src
COPY . .
RUN go build -o /app ./cmd/app

FROM dhi.io/static:20250101@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
COPY --from=build /app /app
ENTRYPOINT ["/app"]
