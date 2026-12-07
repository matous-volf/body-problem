FROM rust:1.100.1-alpine3.24@sha256:18f976945a72e7862f00f6aa3b3c96e4abb0db4316dbb098498b0eb1b936c915 AS builder

RUN rustup target add wasm32-unknown-unknown \
 && cargo install --locked cargo-binstall --version 1.27.0 \
 && cargo binstall --disable-telemetry --no-confirm --locked trunk@0.21.14

COPY ./ /srv/app/
WORKDIR /srv/app/body_problem_web_app

RUN trunk build --release

FROM nginx/nginx-unprivileged:1.31.10-alpine3.24-slim@sha256:9e566993fed30927f10e31dfceb22912b5390f1d8b475f7a804ae38d9fdeb69c

COPY ./body_problem_web_app/docker/web-server-prod/nginx.conf /etc/nginx/nginx.conf
COPY ./body_problem_web_app/docker/web-server-prod/default.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /srv/app/body_problem_web_app/dist/ /var/www/html/public/

#checkov:skip=CKV_DOCKER_3: No user.

HEALTHCHECK CMD ["curl", "--fail", "-H", "Accept: text/html", "http://localhost:80"]
