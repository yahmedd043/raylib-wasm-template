FROM emscripten/emsdk:latest

# Compiles Raylib for WebAssembly

WORKDIR /

RUN git clone --depth 1 https://github.com/raysan5/raylib/ \
    && cd raylib/src \
    && make PLATFORM=PLATFORM_WEB -B

ENV CPATH="/raylib/src"
ENV LIBRARY_PATH="/raylib/src"