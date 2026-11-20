FROM rust:1.100.0-alpine3.24@sha256:8d0e82abfdf9a38071e07cabc5afba4ddbe077631a80e4e742a760c38beadc33 AS builder

RUN rustup target add wasm32-unknown-unknown \
 && cargo install --locked cargo-binstall --version 1.27.0 \
 && cargo binstall --disable-telemetry --no-confirm --locked trunk@0.21.14

COPY ./ /srv/app/
WORKDIR /srv/app/body_problem_web_app

RUN trunk build --release

FROM nginx/nginx-unprivileged:1.31.9-alpine3.24-slim@sha256:75e85a09b0f25bd46d49a9fd85589ffa70b0459c8ed5ee0dc6596fd642e1f829

COPY ./body_problem_web_app/docker/web-server-prod/nginx.conf /etc/nginx/nginx.conf
COPY ./body_problem_web_app/docker/web-server-prod/default.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /srv/app/body_problem_web_app/dist/ /var/www/html/public/

#checkov:skip=CKV_DOCKER_3: No user.

HEALTHCHECK CMD ["curl", "--fail", "-H", "Accept: text/html", "http://localhost:80"]
