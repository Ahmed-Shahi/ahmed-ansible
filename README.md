# ahmed-ansible

Ansible configuration repository for Mock Hackathon #1 (D3 & D5).

## Service Runtime Choice
- **Jenkins**, **Prometheus**, **Grafana**, and **node_exporter** all run natively as **systemd** services on Ubuntu 24.04.

## Roles
- `common`: base packages, OpenJDK 17, Git, AWS CLI v2, Terraform.
- `jenkins`: Jenkins LTS service + required plugins (Git, Workflow Aggregator/Pipeline, Credentials Binding, SSH Agent, AWS Credentials).
- `node_exporter`: Prometheus `node_exporter` on `:9100`.
- `prometheus`: Prometheus server on `:9090` with scrape jobs (Prometheus + DevOps/frontend/backend nodes) and alert rule `InstanceDown`.
- `grafana`: Grafana OSS on `:3000` with auto-provisioned Prometheus datasource, dashboard JSON, and non-default admin password.

## How to Run
1. Copy `inventory/hosts.ini.example` → `inventory/hosts.ini` and fill in your EC2 IPs.
2. Create encrypted secrets file:
   ```bash
   cp group_vars/vault.yml.example group_vars/vault.yml
   # edit group_vars/vault.yml with a strong grafana_admin_password
   ansible-vault encrypt group_vars/vault.yml
   ```
3. Configure the DevOps EC2:
   ```bash
   ansible-playbook site.yml -e @group_vars/vault.yml --ask-vault-pass
   ```
4. Re-run to verify **idempotency** (`changed=0` on steady state).
5. After Terraform provisions DEV EC2s, deploy `node_exporter` to them and re-run Prometheus config:
   ```bash
   ansible-playbook node_exporter.yml
   ansible-playbook site.yml --tags prometheus -e frontend_target_ip=<FE_IP> -e backend_target_ip=<BE_IP>
   ```

## Required Variables / Secrets (Names Only)
| Name | Source | Purpose |
| :--- | :--- | :--- |
| `grafana_admin_user` | `group_vars/vault.yml` | Grafana admin username |
| `grafana_admin_password` | `group_vars/vault.yml` (Vault) | Replaces default `admin` password |
| `frontend_target_ip` | Extra var / `group_vars/all.yml` | Prometheus scrape target for frontend |
| `backend_target_ip` | Extra var / `group_vars/all.yml` | Prometheus scrape target for backend |
