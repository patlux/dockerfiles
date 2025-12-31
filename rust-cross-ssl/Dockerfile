ARG TARGET=aarch64-unknown-linux-musl

# ----------------------------------

FROM ghcr.io/rust-cross/rust-musl-cross:${TARGET} AS base
RUN apt-get update && apt-get install -y \
    build-essential \
    libssl-dev \
    pkg-config \
    upx \
    && rm -rf /var/lib/apt/lists/*

# ----------------------------------

FROM base AS deps-dev
WORKDIR /app

RUN curl -L --proto '=https' --tlsv1.2 -sSf \
  https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh | bash
RUN cargo binstall cargo-watch

RUN cargo install cargo-build-dependencies

COPY Cargo.toml Cargo.lock .
RUN mkdir src && echo "fn main() {}" > src/main.rs \
  && cargo build-dependencies

# ----------------------------------

FROM base AS dev
WORKDIR /app

COPY --from=deps-dev /root/.cargo /root/.cargo
COPY --from=deps-dev /app/target /app/target

COPY . .

CMD ["cargo", "watch", "-x", "run"]

# ----------------------------------

FROM base AS deps-prod
ARG TARGET
WORKDIR /app

RUN cargo install cargo-build-dependencies

COPY Cargo.toml Cargo.lock .
RUN mkdir src && echo "fn main() { println!(\"Something went wrong\") }" > src/main.rs \
  && cargo build-dependencies --release

# ----------------------------------

FROM base AS build
ARG TARGET
WORKDIR /app

COPY --from=deps-prod /root/.cargo /root/.cargo
COPY --from=deps-prod /app/target /app/target

COPY . .

RUN BINARY_NAME=$(grep '^name =' Cargo.toml | head -n1 | sed -E 's/name = "(.*)"/\1/') && \
    cargo build --release --target ${TARGET} && \
    mv target/$TARGET/release/$BINARY_NAME ./app

RUN upx --best --lzma ./app || true

# ----------------------------------

FROM scratch AS runner
WORKDIR /app

COPY --from=public.ecr.aws/docker/library/alpine:3.22.2 /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /app/app /app/app

ENTRYPOINT ["/app/app"]
