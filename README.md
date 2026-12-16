# laptop-setup

Ansible playbook that configures my development laptop. `site.yml` targets `localhost` and includes roles.

## Run

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/ansible-playbook site.yml --ask-become-pass
```

Inventory is `inventory/hosts.yml`, with a local connection. Run the playbook as your user.

## What it configures

- `dnf` writes `/etc/dnf/libdnf5.conf.d/10-laptop.conf`. Defaults skip broken and unavailable packages, do not keep the package cache, and download up to 10 packages at once. Values live in `roles/dnf/defaults/main.yml`. It also adds the RPM Fusion free and nonfree repositories for this Fedora release.
