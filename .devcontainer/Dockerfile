FROM emscripten/emsdk:latest

# Compiles Raylib for WebAssembly

WORKDIR /opt

RUN git clone https://github.com/raysan5/raylib/ \
&& cd raylib \
&& emcmake cmake -S . -B build \
&& cmake --build build