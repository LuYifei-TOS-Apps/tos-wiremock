# WireMock on TOS privacy policy

The NAS administrator operates WireMock and controls its network, stored mappings, logs and backups.

## Processing and storage

WireMock inspects HTTP requests to select matching stubs. Its request journal can hold received request details, such as addresses, headers, query parameters and bodies. Saved mappings and response files are stored under `/tmp/wiremock` in the Docker volume. Use synthetic requests and response samples.

## Sharing and external services

The app listens on NAS loopback by default. Responses are sent to clients that can reach the app. Mappings explicitly configured for proxying can send requests to their configured upstreams. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator manages journal entries, Docker logs, persisted mappings and backups. Review the Docker volume and TOS data options before deleting stored files. For packaging issues, omit private paths, request content and credentials from reports.
