# OPNsense-repos

Independent, unofficial OPNsense package repositories maintained by Guru Pannu.

Each package has its own repository and catalogue. Enable only the repositories you need. The configuration files automatically select the target system ABI.

## Available packages

| Package | Target | Repository configuration |
| --- | --- | --- |
| Blocky UI (`os-blocky-ui-guru`) | OPNsense 26.7 / FreeBSD 15 amd64 | [guru-repo-blockyui.conf](https://gspannu.github.io/OPNsense-repos/blockyui/guru-repo-blockyui.conf) |

Blocky UI is a companion web interface for Blocky DNS. The plugin manages the upstream executable, its service and application updates. [Upstream project](https://github.com/GabeDuarteM/blocky-ui).

## Install Blocky UI

Run as root on a compatible OPNsense system:

```sh
mkdir -p /usr/local/etc/pkg/repos
fetch -o /usr/local/etc/pkg/repos/guru-repo-blockyui.conf https://gspannu.github.io/OPNsense-repos/blockyui/guru-repo-blockyui.conf
pkg update -f -r guru-repo-blockyui
pkg install -r guru-repo-blockyui os-blocky-ui-guru
```

Review the configuration at `/usr/local/bin/blocky-ui.yml` before enabling the service under Services > Blocky UI.

## Upgrade

```sh
pkg update -f -r guru-repo-blockyui
pkg upgrade -n -r guru-repo-blockyui os-blocky-ui-guru
pkg upgrade -r guru-repo-blockyui os-blocky-ui-guru
```

These commands upgrade the OPNsense plugin package, not the upstream application executable. Use the plugin's own update control for the application.

## Remove

```sh
pkg delete os-blocky-ui-guru
rm /usr/local/etc/pkg/repos/guru-repo-blockyui.conf
```

The application executable and local configuration may be retained by the plugin's uninstall procedure.

## Compatibility and trust

Check `pkg config ABI` before installing. ABI matching alone does not establish compatibility with every OPNsense release. These repositories are unsigned, provided over HTTPS, and are not official OPNsense repositories. Install only if you trust the maintainer; keep official OPNsense repositories enabled.

[Hosted repository](https://gspannu.github.io/OPNsense-repos/) | [GitHub project](https://github.com/gspannu/OPNsense-repos)
