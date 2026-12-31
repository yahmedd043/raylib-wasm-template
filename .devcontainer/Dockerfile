FROM emscripten/emsdk:latest

# Compile Raylib for WebAssembly

WORKDIR /

RUN git clone --depth 1 https://github.com/raysan5/raylib/ \
    && emcmake cmake -S raylib -B raylib/build -DBUILD_EXAMPLES=OFF \
    && cmake --build raylib/build -j$(nproc) \
    && cmake --install raylib/build \
    && chown -R ubuntu:ubuntu /raylib