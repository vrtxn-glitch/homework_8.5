FROM gcc:latest AS builder
WORKDIR /app

COPY hello_world.cpp .
RUN g++ -O3 hello_world.cpp -o myapp

FROM debian:bookworm-slim
WORKDIR /app
COPY --from=builder /app/myapp .
CMD ["./myapp"]
