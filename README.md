# chat-server

A gRPC service for chats: create a chat, delete it, send a message.

See also: [auth](https://github.com/Prrromanssss/auth).

**Stack:** Go, gRPC, PostgreSQL, goose, Docker, GitHub Actions

## API

Described in [`chat.proto`](app/api/chat_v1/chat.proto), requests are validated with protoc-gen-validate.

| Method | What it does |
| --- | --- |
| `Create` | Creates a chat for a list of emails |
| `Delete` | Deletes a chat by id |
| `SendMessage` | Saves a message with its sender and time |

Every call is written to an API log table in the same transaction as the change itself.

## Layout

```
app/
├── api/chat_v1/     proto contract
├── cmd/             entry point
├── config/
└── internal/
    ├── api/grpc/    handlers
    ├── service/     business logic and transactions
    ├── repository/  PostgreSQL queries
    └── app/         dependency wiring
build/               Dockerfiles and docker-compose
migrations/          goose migrations
```

Database client and transaction manager come from [platform_common](https://github.com/Prrromanssss/platform_common).

## Development

```
make install-deps    # linter, protoc plugins, goose
make vendor-proto    # third-party proto files
make generate        # code from proto
make test-coverage   # tests with a coverage report
make lint
```
