FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash git curl wget unzip tzdata openssl ca-certificates supervisor \
    && rm -rf /var/lib/apt/lists/*

COPY install.sh /app/install.sh
COPY config.json /etc/config.json
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

WORKDIR /app

RUN chmod +x /app/install.sh && /app/install.sh

# Add the VLESS link to bashrc for easy access
RUN echo 'echo -e "\n✅ VLESS LINK:\nvless://550e8400-e29b-41d4-a716-446655440000@94.130.50.12:443?encryption=none&security=tls&type=xhttp&mode=packet-up&sni=${CODESPACE_NAME}-443.app.github.dev&path=%2F#ghtun"' >> /etc/bash.bashrc

# Start supervisord
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/supervisord.conf"]
