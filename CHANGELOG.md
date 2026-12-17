# Changelog

## [1.8.1](https://github.com/grafana/tilt-extensions/compare/v1.8.0...v1.8.1) (2026-12-17)


### Bug Fixes

* **compose_composer:** address review feedback on x-cc-exec precedence, merging, and string targets ([32349a7](https://github.com/grafana/tilt-extensions/commit/32349a7049fd28c4c4931fcc75569e678b51641b))
* **compose_composer:** preserve explicit entrypoint when x-cc-exec has no startup steps ([e4c29f6](https://github.com/grafana/tilt-extensions/commit/e4c29f6962646ecb9a92cf5bf2f7114dde7bc07c))
* **compose_composer:** preserve explicit entrypoint when x-cc-exec has no startup steps ([67846ed](https://github.com/grafana/tilt-extensions/commit/67846eddc3d50a80f43189fe3af76cc81bfd2cc7))

## [1.8.0](https://github.com/grafana/tilt-extensions/compare/v1.7.5...v1.8.0) (2026-12-17)


### Features

* **compose_composer:** add x-cc-startup and x-cc-exec for composable startup steps ([812c0c9](https://github.com/grafana/tilt-extensions/commit/812c0c9820ae3cca96fcd6b562aec190b5a0c3b1))
* **compose_composer:** add x-cc-startup and x-cc-exec for composable startup steps ([a551229](https://github.com/grafana/tilt-extensions/commit/a551229cf8ed2febce227d5f9009be5c656e5873))


### Bug Fixes

* **compose_composer:** concatenate GF_PLUGINS_FORWARD_HOST_ENV_VARS on deep merge ([#59](https://github.com/grafana/tilt-extensions/issues/59)) ([bed481b](https://github.com/grafana/tilt-extensions/commit/bed481bf42a4bd7e8f657a5d78cb82206d703c93))

## [1.7.5](https://github.com/grafana/tilt-extensions/compare/v1.7.4...v1.7.5) (2026-04-16)


### Bug Fixes

* **compose_composer:** address PR review — fix list replacement and strengthen tests ([2653815](https://github.com/grafana/tilt-extensions/commit/26538156ff7a39d8ab898fc0dbac5a3ffa6a7c4f))
* **compose_composer:** prevent colon heuristic from concatenating atomic Docker Compose keys ([e8dbed1](https://github.com/grafana/tilt-extensions/commit/e8dbed165e590aa8ce88b48209142713d10df6e1))
* **compose_composer:** prevent colon heuristic from concatenating atomic Docker Compose keys ([85c9fab](https://github.com/grafana/tilt-extensions/commit/85c9fab0f7c9cdcf9e880d53569ca387c10de416))
