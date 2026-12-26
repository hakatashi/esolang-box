FROM esolang/build-base AS build

ENV PIETRIC_COMMIT=14376dbefa566e4ca5cb10cb4152bdc65597cd06 \
    STB_COMMIT=1da9ade1e66195252114f5da497f244704a6c58d

RUN apk add --update cmake llvm20-dev llvm20-gtest llvm20-static zlib-dev zstd-dev libxml2-dev && \
    git clone https://github.com/sh-mug/Pietric.git /tmp/Pietric && \
    cd /tmp/Pietric && \
    git checkout $PIETRIC_COMMIT && \
    mkdir /tmp/stb && \
    curl -fsSL -m $TIMEOUT https://raw.githubusercontent.com/nothings/stb/$STB_COMMIT/stb_image.h -o /tmp/stb/stb_image.h && \
    cmake -S . -B build -DLLVM_DIR=/usr/lib/llvm20/lib/cmake/llvm -DFETCHCONTENT_SOURCE_DIR_STB_IMAGE=/tmp/stb && \
    cmake --build build -j$(nproc)

FROM esolang/build-base

# Pietric runs opt and llc of LLVM, and links the program with cc.
RUN apk add --update llvm20 && \
    rm -rf /var/cache/apk/* /tmp/* && \
    ln -s /bin/script /bin/piet-pietric

COPY --from=build /tmp/Pietric/build/Pietric /usr/local/bin/Pietric
COPY script /root/script
