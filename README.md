# Go Blockchain Demo — Learning Project

This is a small Go/Golang learning project that implements a toy blockchain in a single file. It demonstrates blocks, hashes, proof-of-work mining, chain validation, and simple transaction-like block data. It is not production blockchain software.

## Learning Goals

- Practice Go structs and methods.
- Learn how block hashes can link a chain together.
- Understand a tiny proof-of-work loop.
- See how changing block data affects validation.

## Tech Stack

- Go / Golang
- Standard library only: `crypto/sha256`, `encoding/json`, `time`, `strings`, `fmt`

## Application Domain

The demo models a minimal blockchain ledger where each new block contains simple transfer data:

- sender
- receiver
- amount
- previous block hash
- proof-of-work counter

## Project Structure

```text
blockchain-logrocket/
├── blockchain.go
├── go.mod
└── README.md
```

## Running Locally

```bash
go run .
```

Expected output:

```text
true
```

## Tests

No tests are included. Validate with:

```bash
go test ./...
go run .
```

## Configuration / Secrets

No configuration or secrets are required.

## Notes For Future Study

- Add tests for tamper detection.
- Export block fields or add JSON rendering for easier inspection.
- Persist the chain to disk.
- Add real transaction signatures as a separate exercise.

## Git / Remote Publishing

- Intended GitHub repository: `spleen1334/go-blockchain-demo`.

## Suggested GitHub Topics

- go
- golang
- learning-project
- blockchain
- proof-of-work
- hashing
- sha256
- toy-project

## Status

- Personal learning demo.
- Single-file toy blockchain.
- Not production-ready.
