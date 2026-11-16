FROM rust:1.100.0-alpine3.24@sha256:de1e0058543a81ed7b046629167db587c67a94bdf37cce14eb27f0ec83baaffb AS builder

RUN rustup target add wasm32-unknown-unknown \
 && cargo install --locked cargo-binstall --version 1.27.0 \
 && cargo binstall --disable-telemetry --no-confirm --locked trunk@0.21.14

COPY ./ /srv/app/
WORKDIR /srv/app/body_problem_web_app

RUN trunk build --release

FROM nginx/nginx-unprivileged:1.31.8-alpine3.24-slim@sha256:b19233c62309c8e620732244f9d0d0008678854cb9c6c47898817e8dec93a9e3

COPY ./body_problem_web_app/docker/web-server-prod/nginx.conf /etc/nginx/nginx.conf
COPY ./body_problem_web_app/docker/web-server-prod/default.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /srv/app/body_problem_web_app/dist/ /var/www/html/public/

#checkov:skip=CKV_DOCKER_3: No user.

HEALTHCHECK CMD ["curl", "--fail", "-H", "Accept: text/html", "http://localhost:80"]
