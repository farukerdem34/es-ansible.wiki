# Kibana Configuration Playbook

This page documents the Ansible playbook used for configuring Kibana on managed hosts. The playbook automates secure connectivity, service account token setup, and necessary package installation.

## Purpose

- Configure Kibana settings for secure communication with Elasticsearch.
- Dynamically set Elasticsearch host addresses.
- Retrieve and securely store a service account token for Kibana.

## Playbook Breakdown

### 1. Setting Configuration Options

The playbook updates `/etc/kibana/kibana.yml` with the following parameters:

- `server.port`: Sets Kibana’s HTTP port (default: 5601).
- `server.host`: Binds Kibana to all network interfaces (`0.0.0.0`).
- `server.publicBaseUrl`: Configures the public base URL for Kibana.
- `server.ssl.enabled`: Enables SSL for Kibana.
- `server.ssl.certificate` & `server.ssl.key`: Specifies paths for SSL certificate and key.
- `elasticsearch.ssl.certificateAuthorities`: Configures certificate authority for Elasticsearch.
- `elasticsearch.ssl.verificationMode`: Ensures certificate-based verification.

### 2. Configuring Elasticsearch Hosts

The blockinfile task dynamically sets the `elasticsearch.hosts` parameter, listing all hosts in the `loadbalancer` group. This ensures Kibana can connect to all available Elasticsearch nodes:

```yaml
elasticsearch.hosts:
  - https://<loadbalancer1>:9200
  - https://<loadbalancer2>:9200
  ...
```

### 3. Installing jq

The playbook installs `jq`, a command-line JSON processor, which is needed for parsing the service account token response.

### 4. Retrieving Kibana Service Account Token

A `curl` command fetches a service token from Elasticsearch’s secure API endpoint, using the `elastic` user and password.

### 5. Adding Token to Kibana Keystore

The retrieved token is piped into the Kibana keystore using the `kibana-keystore` command-line tool, ensuring secure storage and usage by Kibana.

## Variables

- `elastic_ip`: Constructs the URL for the Elasticsearch API using the first host in the `loadbalancer` group.
- `token_api_endpoint`: API endpoint for service token retrieval.
- `elastic_password`: Password for the `elastic` user (should be securely managed).

## Requirements

- Hosts must be categorized under `kibana` and `loadbalancer` inventory groups.
- SSL certificates should be present at the specified paths.
- Elasticsearch should be running and accessible.

## Security Notes

- Ensure the `elastic_password` is managed securely (consider using Ansible Vault).
- SSL is enabled for both Kibana and Elasticsearch connections.

## Usage

Run the playbook using:

```bash
ansible-playbook -i <inventory_file> kibana_configure.yml
```

## Troubleshooting

- Verify certificate paths and permissions.
- Ensure all hosts in `loadbalancer` are reachable.
- Check for errors in the token retrieval process.

---

**This page is part of the repository’s documentation for infrastructure automation.**