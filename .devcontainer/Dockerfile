FROM emscripten/emsdk:latest

# Compiles Raylib for WebAssembly

WORKDIR /tmp

RUN git clone https://github.com/raysan5/raylib/ \
&& cd raylib \
&& emcmake cmake -S . -B build \
&& cmake --build build \
&& cmake --install build \
&& cd /tmp \
&& rm -rf raylib