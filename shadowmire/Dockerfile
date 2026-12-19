FROM ustcmirror/base:alpine
LABEL maintainer="Keyu Tao <taoky AT ustclug.org>"
ARG COMMIT=072b3403af5cb9a3440365a74c2c0b20050effab

RUN <<EOF
    set -euo pipefail
    apk add --no-cache ca-certificates python3 py3-pip
    pip install --no-cache-dir "https://github.com/taoky/shadowmire/archive/$COMMIT.tar.gz"
    apk del py3-pip
EOF

ADD sync.sh upstream.sh /
