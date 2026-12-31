FROM debian:bookworm-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    g++ \
    clang \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
COPY homework_7.1.cpp .

RUN g++ -O3 -std=c++20 homework_7.1.cpp -o /myapp_gcc && \
    clang++ -O3 -std=c++20 homework_7.1.cpp -o /myapp_clang

FROM debian:bookworm-slim
WORKDIR /app
COPY --from=builder /myapp_gcc .
COPY --from=builder /myapp_clang .

CMD ["sh", "-c", "echo '--- GCC ---' && ./myapp_gcc && echo '--- Clang ---' && ./myapp_clang"]