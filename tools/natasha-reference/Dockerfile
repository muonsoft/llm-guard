FROM python:3.15.3@sha256:d7b6a37ac99f6b70421289ab39653d5afa3442dbf8da38fe9da1faed005561d8

WORKDIR /work

COPY tools/natasha-reference/requirements.lock /tmp/requirements.lock

RUN python -m pip install --disable-pip-version-check --require-hashes -r /tmp/requirements.lock

ENTRYPOINT ["python", "tools/natasha-reference/reference.py"]
