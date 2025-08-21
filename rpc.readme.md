# RPC Contract Changes and Regeneration Guide

This document outlines the steps required to regenerate the Go code for gRPC services when the `.proto` files (RPC contracts) are modified. This process ensures that your Go applications remain synchronized with the latest service definitions.

## Overview of Services

This project contains two gRPC services:

1.  **`helloworld`**: A basic gRPC service that provides a "Hello, World!" greeting.
    *   **Proto File:** `helloworld/api/proto/helloworld.proto`
    *   **Go Module:** `go-grpc-hello-world`
2.  **`greeter`**: A service that acts as a controller/gateway, exposing an HTTP endpoint that internally calls the `helloworld` gRPC service.
    *   **Go Module:** `go-grpc-inter-service`

## Prerequisites

Before regenerating the code, ensure you have the following tools installed:

*   **Protocol Buffers Compiler (`protoc`)**: The command-line tool for generating code from `.proto` files.
    *   [Download `protoc`](https://github.com/protocolbuffers/protobuf/releases)
*   **Go gRPC Plugins**:
    *   `protoc-gen-go`: Go support for Protocol Buffers.
    *   `protoc-gen-go-grpc`: Go support for gRPC.
    *   You can install these using:
        ```bash
        go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
        go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
        ```
*   **Go (Golang)**: Ensure Go is installed and configured correctly.

## Regeneration Steps

Whenever a `.proto` file is modified, you must regenerate the corresponding Go code.

### 1. Regenerate `helloworld` Service Code

Navigate to the `helloworld` directory and run the `protoc` command.

```bash
cd helloworld
protoc --go_out=. --go_opt=paths=source_relative \
    --go-grpc_out=. --go-grpc_opt=paths=source_relative \
    api/proto/helloworld.proto
cd .. # Go back to the root directory
```

### 2. Update Go Modules

After regenerating the code, it's crucial to update the Go modules to ensure all dependencies are correctly resolved and `go.sum` files are synchronized.

For each service, run `go mod tidy`:

```bash
cd helloworld
go mod tidy
cd ..

cd greeter
go mod tidy
cd ..
```

### 3. Rebuild and Restart Docker Compose Services

Finally, rebuild the Docker images for the affected services and restart your Docker Compose environment to apply the changes.

```bash
docker-compose build helloworld greeter
docker-compose up -d --force-recreate
```

This will ensure that your Docker containers are running the latest version of your Go applications with the updated RPC contracts.

## Testing the Services

*   **`helloworld` gRPC endpoint**: `localhost:50051` (gRPC)
*   **`greeter` HTTP endpoint**: `http://localhost:8080/greeter` (HTTP)

You can use `grpcurl` to test the gRPC endpoints:

```bash
# Test helloworld service
grpcurl -plaintext -d '{"name": "World"}' localhost:50051 helloworld.Greeter/SayHello
```

To test the `greeter` HTTP endpoint, simply open `http://localhost:8080/greeter` in your web browser or use `curl`:

```bash
curl http://localhost:8080/greeter
```
