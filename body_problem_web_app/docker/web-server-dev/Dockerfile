FROM rust:1.100.0-alpine3.24@sha256:8d0e82abfdf9a38071e07cabc5afba4ddbe077631a80e4e742a760c38beadc33

RUN rustup target add wasm32-unknown-unknown \
 && cargo install --locked cargo-binstall --version 1.27.0 \
 && cargo binstall --disable-telemetry --no-confirm --locked trunk@0.21.14

COPY ./ /srv/app/
WORKDIR /srv/app/body_problem_web_app

USER 1000:1000

HEALTHCHECK CMD ["curl", "--fail", "-H", "Accept: text/html", "http://localhost:80"]

CMD ["trunk", "serve", "--address", "0.0.0.0"]
