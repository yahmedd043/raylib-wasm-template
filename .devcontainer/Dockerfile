FROM emscripten/emsdk:latest

# Compiles Raylib for WebAssembly

WORKDIR /tmp

RUN git clone --depth 1 https://github.com/raysan5/raylib/ \
    && cd raylib \
    && emcmake cmake -S . -B build \
    && cmake --build build -j$(nproc) \
    && cmake --install build \
    && rm -rf /tmp/raylib