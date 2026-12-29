id node_exporter >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin node_exporter
if [ ! -x /usr/local/bin/node_exporter ]; then
  cd /var/tmp && tar xzf /var/tmp/lgtm-trafic/node_exporter/node_exporter-1.12.1.linux-amd64.tar.gz
  install -m 0755 node_exporter-1.12.1.linux-amd64/node_exporter /usr/local/bin/ && rm -rf node_exporter-1.12.1.linux-amd64
fi
cat > /etc/systemd/system/node_exporter.service <<'EOF2'
[Unit]
Description=Prometheus node_exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter --web.listen-address=:9100
Restart=on-failure
MemoryMax=64M
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF2
systemctl daemon-reload && systemctl enable --now node_exporter && systemctl is-active node_exporter
curl -s http://127.0.0.1:9100/metrics | grep -m1 '^node_uname_info'
