# scorecard-server — hosted scorecard with SQLite-backed history, for k3s.
#
# Build:  ./build.sh
# Test:   podman run --rm -p 8080:8080 -v /tmp/scores:/data ghcr.io/jeks313/scorecard:latest
FROM docker.io/library/golang:1.27-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY main.go .
# modernc.org/sqlite is pure Go, so CGO_ENABLED=0 works fine and keeps the
# final image tiny (no libc needed for the sqlite driver itself).
RUN CGO_ENABLED=0 go build -o /out/scorecard-server .

# debian13: the debian12 image no longer gets Debian's updates (its tzdata and
# ca-certificates were behind on 2026-12-19). Renovate bumps the digest.
FROM gcr.io/distroless/static-debian13:latest@sha256:4c2cd1dee442c9a99924a378c7c126fac8fef14771579ef567c3f2bdd7a5122a
COPY --from=build --chmod=755 /out/scorecard-server /app/scorecard-server
# --chmod: the source files are 640 on disk (no "other" read bit), and the
# pod runs as uid 1000 while COPY lands them owned by root -- without this,
# the server can't open them, and Go's FileServer silently falls back to a
# directory listing instead of erroring.
COPY --chmod=644 web/ /app/web/
WORKDIR /app
ENV WEB_DIR=/app/web \
    DB_PATH=/data/scores.db \
    PORT=8080
EXPOSE 8080
ENTRYPOINT ["/app/scorecard-server"]
