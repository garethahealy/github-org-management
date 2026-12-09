FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796838022@sha256:597d58634e145d840c1508f8c4997e4b3e3a946447f50ab45324ebfcc4769e69

WORKDIR /work/

RUN chown 1001 /work \
    && chmod "g+rwX" /work \
    && chown 1001:root /work

COPY --chown=1001:root --chmod=0755 target/*-runner /work/application

EXPOSE 8080
USER 1001

ENTRYPOINT ["./application"]
