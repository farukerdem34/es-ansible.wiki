# 🖥️ Kibana Installation via `.deb` Package

This playbook automates the installation of Kibana on a designated node by downloading the official `.deb` package directly from Elastic's artifact repository and installing it using APT.

---

## 📂 Playbook: `kibana-installation.yml`

### 🎯 Target Hosts
- Host group: `kibana`

### 🔐 Privilege Escalation
- `become: true` is used to ensure administrative privileges are available for package installation and filesystem changes.

---

## ⚙️ Configuration

### Defined Variables

| Variable          | Default Value                                                | Purpose                                         |
|-------------------|--------------------------------------------------------------|-------------------------------------------------|
| `kibana_deb_url`  | `https://artifacts.elastic.co/downloads/kibana/kibana-9.0.3-amd64.deb` | Remote URL of the Kibana `.deb` installer |
| `kibana_deb_file` | `/tmp/kibana.deb`                                            | Local destination path for the downloaded file  |

---

## 🧱 Task Breakdown

### 1. Install Required Dependencies

```yaml
- name: Ensure dependencies are installed
  apt:
    name: wget
    state: present
    update_cache: true
```

* Installs wget for downloading the package.

* Ensures the local APT package cache is updated.

### 2. Download Kibana Package

```yml
- name: Download Kibana .deb package
  get_url:
    url: "{{ kibana_deb_url }}"
    dest: "{{ kibana_deb_file }}"
    mode: '0644'
```

* Uses get_url module to fetch the specified version of Kibana.

* Downloads the binary directly to /tmp with safe file permissions.

### 3. Install .deb File

```yml
- name: Install Kibana .deb package
  apt:
    deb: "{{ kibana_deb_file }}"
    state: present

    Leverages the apt module with deb option to install the binary package.

    Ensures idempotent installation (skips if already installed).
```

## 📎 Considerations

* Architecture: The .deb file must match the system architecture (amd64 in this case).
* Firewall: Ensure port 5601 (default Kibana port) is allowed if external access is required.
* System Requirements: Requires a Debian-based OS (e.g., Ubuntu 20.04+).