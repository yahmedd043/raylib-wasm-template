FROM emscripten/emsdk:latest

# WIP - modify according to repository name
RUN git config --global --add safe.directory /workspaces/git config --global --add safe.directory /workspaces/raylib-wasm-template

WORKDIR /tmp
RUN git clone https://github.com/raysan5/raylib/ \
&& cd raylib \
&& emcmake cmake -H . -B build \
&& cd /tmp && rm -rf raylib