FROM gcc:16.2.0 AS gcc

FROM esolang/ubuntu-base

# Use the GCC built by the official gcc image instead of the (older) one from Ubuntu.
COPY --from=gcc /usr/local/bin /usr/local/bin
COPY --from=gcc /usr/local/include /usr/local/include
COPY --from=gcc /usr/local/lib /usr/local/lib
COPY --from=gcc /usr/local/lib64 /usr/local/lib64
COPY --from=gcc /usr/local/libexec /usr/local/libexec

RUN printf '/usr/local/lib64\n/usr/local/lib\n' > /etc/ld.so.conf.d/000-local-lib.conf && \
    ldconfig && \
    ln -s /bin/script /bin/cpp-gcc

COPY script /root/script
