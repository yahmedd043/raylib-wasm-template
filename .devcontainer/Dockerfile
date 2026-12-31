FROM emscripten/emsdk:latest

# Compiles Raylib for WebAssembly

WORKDIR /tmp

RUN git clone --depth 1 https://github.com/raysan5/raylib/ \
    && emcmake cmake -S raylib -B raylib/build -DBUILD_EXAMPLES=OFF \
    && cmake --build raylib/build -j$(nproc) \
    && cmake --install raylib/build \
    && rm -rf /tmp/raylib