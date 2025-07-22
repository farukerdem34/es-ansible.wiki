### 📦 Installing Elasticsearch from `.deb` Package

This playbook automates the process of downloading and installing the official Elasticsearch `.deb` package on both `elasticsearch_master` and `elasticsearch_nodes` groups. It is particularly useful for custom deployments that avoid external package managers or when you want more control over the installation process.

---

#### 🧾 File: `elasticsearch-installation.yml`

##### 🎯 Target Hosts

* `elasticsearch_master`
* `elasticsearch_nodes`

##### 🔐 Privilege Escalation

* `become: true` is used to run tasks with elevated privileges.

---

### 🛠️ Tasks Breakdown

#### 1. **Install Required Dependency**

Installs `wget`, which is used to download the Elasticsearch `.deb` file.

```yaml
apt:
  name: wget
  state: present
  update_cache: true
```

#### 2. **Download `.deb` Package**

Uses the `get_url` module to download the specified Elasticsearch version to `/tmp/elasticsearch.deb`.

```yaml
get_url:
  url: "{{ elasticsearch_deb_url }}"
  dest: "{{ elasticsearch_deb_file }}"
  mode: '0644'
```

* URL defaults to: `https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.0.3-amd64.deb`
* Destination file: `/tmp/elasticsearch.deb`

#### 3. **Install the Downloaded Package**

Installs the `.deb` package using Ansible’s `apt` module.

```yaml
apt:
  deb: "{{ elasticsearch_deb_file }}"
  state: present
```

---

### 🔁 Reusability & Customization

You can easily update the Elasticsearch version by changing the value of `elasticsearch_deb_url` in the `vars` section:

```yaml
elasticsearch_deb_url: "https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-X.Y.Z-amd64.deb"
```
