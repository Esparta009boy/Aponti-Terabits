FROM docker:27-dind

RUN apk add --no-cache openssh-server bash ca-certificates

RUN addgroup -S docker || true
RUN adduser -D -s /bin/bash -G docker terabits-deploy
RUN sed -i 's/^terabits-deploy:!/terabits-deploy:*/' /etc/shadow

RUN mkdir -p /home/terabits-deploy/.ssh /opt/terabits/apps /etc/ssh/host_keys \
    && chown -R terabits-deploy:terabits-deploy /home/terabits-deploy /opt/terabits/apps \
    && chmod 700 /home/terabits-deploy/.ssh \
    && chmod 755 /opt/terabits/apps

COPY sshd_config /etc/ssh/sshd_config
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 22
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]