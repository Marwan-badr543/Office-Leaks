# ==============================================================================
# Stage 1: Builder (Install Python dependencies into a virtual env using uv)
# ==============================================================================

# Use Python 3.12 slim (Debian Bookworm) as the build base image
FROM python:3.12-slim-bookworm AS builder

# Prevent Python from writing .pyc files during build
ENV PYTHONDONTWRITEBYTECODE=1

# Force Python output to print immediately without buffering
ENV PYTHONUNBUFFERED=1

# Set the working directory inside the builder stage
WORKDIR /app

# Copy the pinned `uv` binary (exact version, not `latest`) from the official uv image
COPY --from=ghcr.io/astral-sh/uv:0.6.14 /uv /usr/local/bin/uv

# Create an isolated virtual environment at /opt/venv using uv
RUN uv venv /opt/venv

# Tell uv and Python to use /opt/venv as the active virtual environment
ENV VIRTUAL_ENV=/opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy requirements.txt from repo root first so Docker caches `uv pip install`
COPY requirements.txt .

# Install project dependencies + pinned gunicorn (for production WSGI serving) with uv
RUN uv pip install --no-cache -r requirements.txt gunicorn==23.0.0


# ==============================================================================
# Stage 2: Runner (Minimal, non-root production runtime)
# ==============================================================================

# Start from a clean Python 3.12 slim image for the final runtime
FROM python:3.12-slim-bookworm AS runner

# Prevent Python from writing .pyc bytecode files to disk
ENV PYTHONDONTWRITEBYTECODE=1

# Ensure logs appear immediately in `docker logs`
ENV PYTHONUNBUFFERED=1

# Set the working directory inside the final container
WORKDIR /app

# Create a dedicated non-root system group and user for security
RUN groupadd --system --gid 1001 appgroup \
    && useradd --system --uid 1001 --gid appgroup appuser

# Copy the pre-built virtual environment from Stage 1 (uv is not copied into final runtime)
COPY --from=builder /opt/venv /opt/venv

# Activate the virtual environment by putting /opt/venv/bin first in PATH
ENV PATH="/opt/venv/bin:$PATH"

# Copy the Django backend source code into /app (filtered by .dockerignore)
COPY --chown=appuser:appgroup office_leaks/ .

# Ensure logs directory exists and give appuser ownership of /app (for logs & SQLite writes)
RUN mkdir -p /app/logs \
    && chown -R appuser:appgroup /app

# Switch from root to the non-root `appuser`
USER appuser

# Document that the Django/Gunicorn server listens on port 8000
EXPOSE 8000

# Define a healthcheck that pings the Django server every 30s (any HTTP status < 500 = healthy)
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request, urllib.error; \
try: r = urllib.request.urlopen('http://127.0.0.1:8000/'); exit(0 if r.status < 500 else 1) \
except urllib.error.HTTPError as e: exit(0 if e.code < 500 else 1) \
except Exception: exit(1)"

# Start Django using Gunicorn bound to 0.0.0.0:8000
CMD ["gunicorn", "office_leaks.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]
