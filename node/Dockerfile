# rad, radicle-node and git-remote-rad from the upstream static (musl) release.
# VERSION and the checksums are bumped by scripts/update after verifying the release signature.
FROM alpine:3.24 AS fetch
ARG TARGETARCH
ARG VERSION=1.11.0
ARG SHA256_AMD64=91b92c9d44c801b5c3c414dd73ea5f7c2da5f066aaf21e45dcba4fcac1a22c5a
ARG SHA256_ARM64=f6b57651fd547f7b613cc51a7b32d8cf08ed675a6a2efc6bc75fe489d4dd51ca
RUN apk add --no-cache curl xz
WORKDIR /dl
RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) t=x86_64;  sum=$SHA256_AMD64 ;; \
      arm64) t=aarch64; sum=$SHA256_ARM64 ;; \
      *) echo "unsupported arch: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    r=radicle-$VERSION-$t-unknown-linux-musl; \
    curl -fsSLO https://files.radicle.dev/releases/$VERSION/$r.tar.xz; \
    echo "$sum  $r.tar.xz" | sha256sum -c -; \
    mkdir /out; \
    tar -xJf $r.tar.xz --strip-components=2 -C /out $r/bin

FROM alpine:3.24
# radicle-node shells out to git for fetches
RUN apk add --no-cache git ca-certificates \
 && adduser -D -u 1000 -h /var/lib/radicle radicle
COPY --from=fetch /out/ /usr/local/bin/
ENV RAD_HOME=/var/lib/radicle
USER 1000
EXPOSE 8776
ENTRYPOINT ["radicle-node"]
