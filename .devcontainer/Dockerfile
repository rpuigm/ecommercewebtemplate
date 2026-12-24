FROM mcr.microsoft.com/devcontainers/base:debian-13

ENV DEBIAN_FRONTEND=noninteractive

ARG MAVEN_VERSION=3.9.14
ARG NODE_VERSION=18

# Herramientas básicas y JDK
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    bash \
    git \
    unzip \
    gnupg2 \
    ca-certificates \
    openjdk-21-jdk \
    && rm -rf /var/lib/apt/lists/*

# Java
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
ENV PATH="${JAVA_HOME}/bin:${PATH}"

# Maven
RUN curl -fsSL \
    "https://archive.apache.org/dist/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz" \
    | tar -xz -C /opt \
    && ln -s "/opt/apache-maven-${MAVEN_VERSION}/bin/mvn" /usr/local/bin/mvn

# Node.js
RUN curl -fsSL "https://deb.nodesource.com/setup_${NODE_VERSION}.x" \
    | bash - \
    && apt-get update \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# Angular CLI y Copilot CLI
RUN npm install -g @angular/cli \
    && npm install -g @githubnext/copilot-cli
