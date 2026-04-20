# GLPI Agent Proxy Docker

Deploying a GLPI Inventory Agent in proxy mode via Docker Compose allows a single containerized agent to act as a gateway, collecting inventory from a local or isolated network and forwarding it to a central GLPI server.

## Prerequisites

- Docker
- Docker Compose
- A running GLPI server with the Inventory plugin enabled

## Configuration

Edit the `docker-compose.yaml` file to replace the placeholder values with your actual values:

- `GLPI_AGENT_SERVER`: The URL of your central GLPI server
- `GLPI_AGENT_TAG`: An optional tag to identify this proxy agent
- `GLPI_AGENT_PROXY_SERVER_PLUGIN`: Enable the proxy server plugin

## Usage

```bash
# Start the proxy agent
docker-compose up -d

# Stop the proxy agent
docker-compose down
```

## Futher Exploration

- Learn about [chained proxies](https://glpi-agent.readthedocs.io/en/latest/plugins/proxy-server-plugin.html) for complex, multi-layered network architectures from the GLPI Agent Documentation.