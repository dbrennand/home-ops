# Unattended upgrades

The `unattended_upgrades_playbook.yml` playbook enables daily APT package
list refreshes and unattended upgrades on the `unattended_upgrades` inventory
group. It currently includes the two Raspberry Pis and the Ubuntu VPS.

Run from the repository root with privilege escalation available.

```bash
ansible-playbook unattended_upgrades_playbook.yml --check --diff
ansible-playbook unattended_upgrades_playbook.yml
```

Use `--limit pi01.net.dbren.uk` to deploy to one host first. The distribution's
default unattended-upgrades origins determine which updates are installed.
On Raspberry Pi OS, the playbook also permits packages from the Raspbian and
Raspberry Pi Foundation origins for the installed codename. These origins may
include non-security updates. Automatic reboots are disabled. Reboot manually
when required.

To inspect the effective policy without installing updates, run the following
on the host.

```bash
sudo unattended-upgrade --dry-run --debug
systemctl status apt-daily.timer apt-daily-upgrade.timer
```

APT and unattended-upgrades logs are under `/var/log/apt/` and
`/var/log/unattended-upgrades/` respectively.
