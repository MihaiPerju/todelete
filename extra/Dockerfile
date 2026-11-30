FROM python:3.12-slim
WORKDIR /srv
COPY index.html .
CMD ["sh", "-c", "python -m http.server ${PORT:-9000}"]
