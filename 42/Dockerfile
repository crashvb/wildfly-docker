FROM crashvb/supervisord:202612232218@sha256:d8f812a2b7e3ff7aa1d7f61448f70da3e92eb20564fc0bcc5169805397f26600
ARG org_opencontainers_image_created=undefined
ARG org_opencontainers_image_revision=undefined
LABEL \
	org.opencontainers.image.authors="Richard Davis <crashvb@gmail.com>" \
	org.opencontainers.image.base.digest="sha256:c34c3308e38aeea845695ff009b75200fa7d03b8adb0697c09f08971f34ae560" \
	org.opencontainers.image.base.name="crashvb/supervisord:202612221604" \
	org.opencontainers.image.created="${org_opencontainers_image_created}" \
	org.opencontainers.image.description="Image containing wildfly." \
	org.opencontainers.image.licenses="Apache-2.0" \
	org.opencontainers.image.source="https://github.com/crashvb/wildfly-docker" \
	org.opencontainers.image.revision="${org_opencontainers_image_revision}" \
	org.opencontainers.image.title="crashvb/wildfly" \
	org.opencontainers.image.url="https://github.com/crashvb/wildfly-docker"

# Install packages, download files ...
ARG WILDFLY_SHA256=58bf4e41f8667a18611faedaa52f52668c21508d0ee1f67a039b5be96b7373ee
ENV WILDFLY_HOME=/usr/share/wildfly WILDFLY_VERSION=42.0.1.Final
ENV JBOSS_HOME=${WILDFLY_HOME}
# Note: https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=863199
# hadolint ignore=DL4006
RUN mkdir --parents /usr/share/man/man1 && \
	docker-apt openjdk-25-jdk-headless procps unzip && \
	wget --quiet --output-document=/tmp/wildfly.zip \
		"https://github.com/wildfly/wildfly/releases/download/${WILDFLY_VERSION}/wildfly-${WILDFLY_VERSION}.zip" && \
	echo "${WILDFLY_SHA256}  /tmp/wildfly.zip" | sha256sum --check --strict && \
	unzip -q /tmp/wildfly.zip -d /usr/share && \
	mv /usr/share/wildfly-${WILDFLY_VERSION} ${WILDFLY_HOME} && \
	rm --force /tmp/wildfly.zip

# Configure: wildfly
ENV LAUNCH_JBOSS_IN_BACKGROUND=true
RUN useradd --comment="Wildfly Daemon" --home=${WILDFLY_HOME} --shell=/bin/bash wildfly && \
	chown --recursive wildfly:wildfly ${WILDFLY_HOME}

# Configure: profile
RUN echo "export JBOSS_HOME=${JBOSS_HOME}\nexport WILDFLY_HOME=${WILDFLY_HOME}" > /etc/profile.d/wildfly.sh && \
	chmod 0755 /etc/profile.d/wildfly.sh

# Configure: supervisor
COPY supervisord.wildfly.conf /etc/supervisor/conf.d/wildfly.conf

# Configure: entrypoint
COPY entrypoint.wildfly /etc/entrypoint.d/wildfly

# Configure: healthcheck
COPY healthcheck.wildfly /etc/healthcheck.d/wildfly

EXPOSE 8080/tcp 8443/tcp
