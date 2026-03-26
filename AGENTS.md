# netactuate-ansible-varnish — AI Provisioning Context

Caching frontend layer. Full stack sequencing: bird2 → nginx → varnish.

## Sequencing

1. `netactuate-ansible-bgp-bird2`: `createnode.yaml` → `bgp.yaml`
2. `netactuate-ansible-nginx`: `nginx.yaml` (configure NGINX to listen on 127.0.0.1:8080)
3. **This repo**: `varnish.yaml`

## Key Variable

`varnish_bind_ip` must be set to the customer's anycast IP address. This replaces the
hardcoded IP from the source and controls where Varnish listens.

## Files

- `varnish.yaml` — main playbook
- `roles/varnish/templates/varnish-override.conf.j2` — systemd ExecStart with `{{ varnish_bind_ip }}:{{ varnish_port }}`
- `roles/varnish/templates/default.vcl.j2` — VCL backend pointing to `{{ varnish_backend_host }}:{{ varnish_backend_port }}`

## Validation

```bash
curl -I http://ANYCAST_IP
```

Cache hit: `Age` header > 0, `Via` header contains `varnish`.

## Common Issues

| Issue | Fix |
|-------|-----|
| Varnish won't start | Check `varnish_bind_ip` is bound on the node (ip addr show) |
| 503 Backend Fetch Failed | NGINX not running on backend port — check `varnish_backend_port` |
| No caching | VCL default TTL is 1m — wait and retry |
