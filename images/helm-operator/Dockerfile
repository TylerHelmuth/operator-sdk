# Build the manager binary
FROM --platform=$BUILDPLATFORM golang:1.27 AS builder
ARG TARGETARCH

WORKDIR /workspace
# Copy the Go Modules manifests
COPY go.mod go.mod
COPY go.sum go.sum
# cache deps before building and copying source so that we don't need to re-download as much
# and so that source changes don't invalidate our downloaded layer
RUN go mod download

# Copy the go source
COPY . .

# Build
RUN GOOS=linux GOARCH=$TARGETARCH make build/helm-operator

# Final image. helm-operator is a static binary (CGO_ENABLED=0), so it needs no
# OS packages. A distroless static base avoids the CVEs that come with UBI's.
FROM gcr.io/distroless/static-debian13

ENV HOME=/opt/helm \
    USER_UID=1001

WORKDIR ${HOME}
USER ${USER_UID}

COPY --from=builder /workspace/build/helm-operator /usr/local/bin/helm-operator

ENTRYPOINT ["/usr/local/bin/helm-operator", "run", "--watches-file=./watches.yaml"]
