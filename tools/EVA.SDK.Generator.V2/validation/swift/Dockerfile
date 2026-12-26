FROM swift:6.4.4-jammy@sha256:4249be9d1cdb1bd41d99d0c47c3df8f8bbeb5e89d844ccbe5875c23eb38b43f7

RUN mkdir /src
WORKDIR /src

RUN swift package init --type executable
COPY ./src/ ./Sources/

RUN swift build --jobs 4 -Xswiftc -Onone