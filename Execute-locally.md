Use Dockerfile

```
# -------- Stage 1: build LaTeXML from HEAD -----------------
FROM debian:bookworm-slim AS build

# Basic tool-chain + runtime libs needed by LaTeXML
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      build-essential git perl cpanminus \
      pkgconf libxml-libxslt-perl \
      libxml2-dev libxslt1-dev libtext-unidecode-perl \
      libjson-xs-perl libarchive-zip-perl libfile-which-perl \
      ghostscript imagemagick && \
    rm -rf /var/lib/apt/lists/*

# Pull the newest commit every time we build
WORKDIR /opt

# 1 locally cloned
COPY . /opt/LaTeXML

# 2 for checkout from GitHub
# RUN git clone --depth 1 https://github.com/brucemiller/LaTeXML.git

# 3 for checkout from own Github
# RUN git clone --depth 1 https://github.com/brucemiller/LaTeXML.git

WORKDIR /opt/LaTeXML

# Install Perl deps that are not available as Debian packages
RUN cpanm --quiet --notest --installdeps .

# Classic Perl build-install dance
RUN perl Makefile.PL && make -j"$(nproc)" && make install

# -------- Stage 2: runtime image (trimmed) ------------------
FROM debian:bookworm-slim

# Copy binaries and Perl libs from builder layer
COPY --from=build /usr/local /usr/local

# Tiny base packages useful at runtime
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        perl-base perl-modules-5.36 \        
        libfile-which-perl \                 
        libjson-xs-perl \
        libtext-unidecode-perl \
        libarchive-zip-perl \
        libpod-parser-perl \                 
        libxml-libxml-perl \                 
        libxml-libxslt-perl \                
        libxml2 libxslt1.1 ghostscript && \
    rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["latexmlc"]
CMD ["--help"]


```

build

`docker buildx build -t latexml:git .`

run

`docker run --rm -v "$(pwd)":/data latexml:git /data/paper.tex --dest=/data/paper.html`