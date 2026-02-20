# Mullvad Proxy Pool

HTTP proxy pool powered by [gluetun](https://github.com/qdm12/gluetun) and [Mullvad VPN](https://mullvad.net). Runs 3 proxy instances with different WireGuard exit servers, providing IP rotation for applications that need it.

Each proxy is an independent gluetun container with its own WireGuard tunnel and exit IP. Traffic routed through any proxy exits through a different Mullvad server.

## Prerequisites

- Docker with Compose v2
- [Mullvad VPN](https://mullvad.net) account
- WireGuard keys registered with Mullvad (up to 5 per account)

## Quick Start

```bash
# 1. Copy the example env file
cp .env.example .env

# 2. Edit .env with your Mullvad WireGuard credentials
#    (see "Getting WireGuard Keys" below)
nano .env

# 3. Start the proxy pool
docker compose up -d

# 4. Verify — should show a Mullvad exit IP, not your real IP
curl --proxy http://127.0.0.1:8888 https://am.i.mullvad.net/json
```

## Proxy Endpoints

| Proxy | Port | Default Exit |
|-------|------|--------------|
| proxy-1 | 8888 | Los Angeles, USA |
| proxy-2 | 8889 | New York, USA |
| proxy-3 | 8890 | Frankfurt, Germany |

All proxies are plain HTTP proxies. Use them with `http_proxy` / `https_proxy` environment variables or `--proxy` flag with curl.

## Getting WireGuard Keys

1. Log in to your [Mullvad account](https://mullvad.net/en/account)
2. Go to **WireGuard configuration**
3. Generate keys — you need one key per proxy instance (3 total)
4. Each key gets a private key and an assigned address (e.g., `10.67.50.32/32`)
5. Copy the private key and address into your `.env` file

Alternatively, use the Mullvad CLI:

```bash
mullvad account login YOUR_ACCOUNT_NUMBER
mullvad tunnel wireguard key regenerate
```

Or register keys via the [Mullvad API](https://api.mullvad.net/www/api/):

```bash
# Generate a WireGuard keypair
wg genkey | tee privatekey | wg pubkey > publickey

# Register with Mullvad
curl -sSL https://api.mullvad.net/wg/ \
  -d account=YOUR_ACCOUNT_NUMBER \
  --data-urlencode pubkey=$(cat publickey)
# Returns the assigned address (e.g., 10.67.50.32/32)
```

## Health Checks

Each container exposes a health check on port 9999 (internal only). Docker reports container health status:

```bash
# Check all container health
docker compose ps

# Check specific proxy
docker inspect --format='{{.State.Health.Status}}' mullvad-proxy-1
```

## Kubernetes Integration

This proxy pool is designed to work with [jupyterlab-claude](https://github.com/kub0-ai/jupyterlab-claude) and other K8s workloads that need proxy routing.

### Creating the K8s Secret

After starting the proxy pool, create a secret with the proxy URLs for your pods:

```bash
# Replace HOST with the IP/hostname where Docker Compose is running
kubectl create secret generic proxy-pool-config \
  --namespace YOUR_NAMESPACE \
  --from-literal=proxy_urls="http://HOST:8888,http://HOST:8889,http://HOST:8890"
```

### Using with jupyterlab-claude

1. Deploy this proxy pool on a host accessible from your cluster
2. Create the secret in your JupyterLab namespace
3. Enable the Mullvad feature in your Helm values:

```yaml
mullvad:
  enabled: true
  proxySecretName: proxy-pool-config
```

4. Inside JupyterLab, use the `%proxy` magic:

```python
%proxy mullvad       # Connect through random proxy
%proxy mullvad 2     # Connect through proxy-2 specifically
%proxy status        # Show current exit IP
%proxy off           # Disconnect
```

## Exit Server Locations

Configure exit servers in your `.env` file. See the [full server list](https://mullvad.net/en/servers) for available countries and cities.

```env
PROXY1_COUNTRY=USA
PROXY1_CITY=Los Angeles CA
PROXY2_COUNTRY=Japan
PROXY2_CITY=Tokyo
PROXY3_COUNTRY=Switzerland
PROXY3_CITY=Zurich
```

## Scaling

To add more proxies, duplicate a service block in `docker-compose.yml` with a new port and key index. Each proxy requires its own WireGuard key (max 5 per Mullvad account).

## License

MIT
