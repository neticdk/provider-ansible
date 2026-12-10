FROM python:3.13-alpine3.22 AS build-base
RUN apk --no-cache add gcc musl-dev libffi-dev && pip install --upgrade "pip==26.0"
RUN mkdir -p /wheels
# Pinned because the provider parses the runner's output as JSON, and a
# warning on stdout breaks it: cryptography 51 warns from ansible-core 2.22.
RUN python -m pip wheel ansible==14.1.0 ansible-core==2.21.1 ansible-runner==2.4.3 cryptography==49.0.0 distlib==0.4.3 --wheel-dir=/wheels

FROM python:3.13-alpine3.22
RUN apk --no-cache add ca-certificates bash openssh-client git dumb-init sshpass age && pip install --upgrade "pip==26.0"
COPY --from=build-base /wheels/* /wheels/
RUN python -m pip install --no-index --find-links=/wheels ansible ansible-runner distlib && \
    rm -r /wheels

ARG TARGETOS
ARG TARGETARCH

ADD "bin/${TARGETOS}_${TARGETARCH}/provider" /usr/local/bin/crossplane-ansible-provider

# As of Crossplane v1.3.0 provider controllers run as UID 2000.
# https://github.com/crossplane/crossplane/blob/v1.3.0/internal/controller/pkg/revision/deployment.go#L32
RUN adduser --disabled-password --uid 2000 ansible
RUN passwd -d ansible

ADD .gitconfig /home/ansible/.gitconfig

RUN mkdir /ansibleDir /.ansible
RUN chown ansible /ansibleDir /.ansible


EXPOSE 8080
USER ansible
ENTRYPOINT ["/usr/bin/dumb-init", "crossplane-ansible-provider"]
