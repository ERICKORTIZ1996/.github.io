# Python 3.10 base image.
# scikit-learn must stay < 1.2 so the notebook's sklearn.datasets.load_boston
# keeps working, and that scikit-learn line only ships wheels for Python <= 3.11.
# Python 3.10 has prebuilt wheels for the full pinned dependency set.
FROM python:3.10-slim-bookworm

ENV PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# System packages: git/curl for tooling, plus runtime libs used by
# matplotlib/scipy wheels.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        git \
        curl \
        ca-certificates \
        libgomp1 \
        libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*
