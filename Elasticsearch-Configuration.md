# ⚙️ Elasticsearch Configuration

This Ansible playbook configures essential settings in the `elasticsearch.yml` file across all nodes in the `elasticsearch_master` and `elasticsearch_nodes` groups. It sets up the cluster name, node name, network binding, and HTTP port to ensure proper Elasticsearch cluster formation and access.

---

## 📄 Playbook: `elasticsearch-configure.yml`

### 🎯 Target Hosts
- `elasticsearch_master`
- `elasticsearch_nodes`

### 🔐 Privilege Escalation
- This playbook uses `become: true` to allow modification of system configuration files like `/etc/elasticsearch/elasticsearch.yml`.

---

## ⚙️ Configuration Parameters

The following configuration keys are updated or inserted into `/etc/elasticsearch/elasticsearch.yml`:

| Key             | Default Value         | Description |
|------------------|------------------------|-------------|
| `cluster.name`   | `es-cluster`           | Sets the logical name of the cluster. |
| `node.name`      | From inventory var     | Assigns the node's name from `node_name` variable in `inventory.ini`. |
| `network.host`   | `0.0.0.0`              | Binds Elasticsearch to all interfaces (external access). |
| `http.port`      | `9200`                 | Sets the port for Elasticsearch’s HTTP interface. |

---

## 🧠 How It Works

This playbook uses `ansible.builtin.lineinfile` in a loop to ensure each configuration line is correctly set in `elasticsearch.yml`:

```yaml
- name: Set multiple config lines
  ansible.builtin.lineinfile:
    path: /etc/elasticsearch/elasticsearch.yml
    regexp: "^#?{{ item.key }}:"
    line: "{{ item.key }}: {{ item.value }}"
    backrefs: true 
  loop:
    - { key: 'cluster.name', value: '{{ cluster_name }}' }
    - { key: 'node.name', value: '{{ node_name }}' }
    - { key: 'network.host', value: '{{ network_host }}' }
    - { key: 'http.port', value: '{{ http_port }}' }
```

## 🔧 Customization

You can override the configuration by defining different variables:

```yml
cluster_name: "custom-cluster"
network_host: "192.168.0.1"
http_port: "9300"
```

Example inventory file usage:

```ini
[elasticsearch_master]
192.168.1.10 node_name=es-master

[elasticsearch_nodes]
192.168.1.11 node_name=es-data-1
192.168.1.12 node_name=es-data-2

```
