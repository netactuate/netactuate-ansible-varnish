# netactuate-ansible-varnish

Deploys Varnish as a caching frontend on existing anycast worker nodes. Varnish sits in
front of NGINX, caching responses and serving them from the nearest PoP.

Typical stack order:
1. [netactuate-ansible-bgp-bird2](https://github.com/netactuate/netactuate-ansible-bgp-bird2) — provision + BGP
2. [netactuate-ansible-nginx](https://github.com/netactuate/netactuate-ansible-nginx) — backend web server
3. **This repo** — Varnish caching frontend

## What This Deploys

On each existing anycast node:

1. Varnish installed and enabled
2. Systemd override binding Varnish to the anycast IP on the configured port
3. VCL configuration proxying to the local NGINX backend
4. Cache TTL of 1 minute by default

## Prerequisites

- Existing anycast nodes with BGP established
- NGINX deployed and serving on the backend port (default: 8080 on localhost)
- Ansible venv already set up

## Configuration

### group_vars/all

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `varnish_bind_ip` | string | `"0.0.0.0"` | IP Varnish listens on — set to your anycast IP |
| `varnish_port` | integer | `80` | Port Varnish listens on |
| `varnish_backend_host` | string | `"127.0.0.1"` | Backend server address |
| `varnish_backend_port` | integer | `8080` | Backend server port |
| `varnish_memory` | string | `"256m"` | Varnish cache storage size |

### Inventory

Reuse the `hosts` file from your BGP/NGINX deployment.

## Deployment

```bash
source .venv/bin/activate
ansible-playbook varnish.yaml
```

## Validation

```bash
curl -I http://YOUR_ANYCAST_IP
```

Look for:
- `Via:` header containing `varnish` — confirms Varnish is serving
- `Age:` header — non-zero value indicates a cache hit
- `X-Varnish:` header — Varnish request ID

First request (cache miss):
```
Age: 0
```

Second request (cache hit):
```
Age: >0
```

## Teardown

Varnish is removed when the underlying nodes are deleted via
`ansible-playbook deletenode.yaml` in the BGP playbook.

## Related Resources

- [netactuate-ansible-bgp-bird2](https://github.com/netactuate/netactuate-ansible-bgp-bird2)
- [netactuate-ansible-nginx](https://github.com/netactuate/netactuate-ansible-nginx)
- [Varnish Documentation](https://varnish-cache.org/docs/)

## Need Help?

- NetActuate support: support@netactuate.com
