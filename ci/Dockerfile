FROM python:3.12.16-slim-bookworm@sha256:1475c4f5b6bcb7d35e57661d6f5d7429ec4041275633c15f2b49350ac898276d
COPY ci/backend.txt /opt/commitkin/backend.txt
RUN python -m pip download --no-cache-dir --only-binary=:all: --require-hashes -d /opt/commitkin/wheels -r /opt/commitkin/backend.txt
COPY requirements.txt /opt/commitkin/requirements.txt
RUN python -m pip download --no-cache-dir --only-binary=:all: --require-hashes -d /opt/commitkin/wheels -r /opt/commitkin/requirements.txt
