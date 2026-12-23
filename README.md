# OPNsense-repos

Independent, unofficial OPNsense package repositories maintained by Guru Pannu.

Each package has its own repository and catalogue. Enable only the repositories you need. The configuration files automatically select the target system ABI.

### 1. Available packages

| Package | Target | Repository configuration |
| --- | --- | --- |
| Blocky UI (`os-blocky-ui-guru`) | OPNsense 26.7 / FreeBSD 15 amd64 | (https://gspannu.github.io/OPNsense-repos/blockyui/guru-repo-blockyui.conf) |

### 2. Install Individual Plugins

Login to OPNsense shell.
1. Execute the below commands in OPNsense shell (either as root user or use sudo)
```
sudo fetch -o /usr/local/etc/pkg/repos/guru-repo-blockyui.conf https://gspannu.github.io/OPNsense-repos/blockyui/guru-repo-blockyui.conf;
sudo pkg update -f;
```
2. On OPNsense, login to GUI. Go to System> Firmware> Plugins, Enable Show Community Plugins.
3. Search for guru, it will list a few plugins like BlockyUI, <others>, etc...
4. Install the required plugin.
5. Refresh the browser page to reload OPNsense GUI.

or do everything manually and Run as root on a compatible OPNsense system:
```sh
mkdir -p /usr/local/etc/pkg/repos; #if not already present
fetch -o /usr/local/etc/pkg/repos/guru-repo-blockyui.conf https://gspannu.github.io/OPNsense-repos/blockyui/guru-repo-blockyui.conf;
pkg update -f -r guru-repo-blockyui;
# use the OPNsense Firmware plugins GUI to install or execute
pkg install -r guru-repo-blockyui os-blocky-ui-guru; 
```
_Replace the links above as suitable for the individual plugin you wish to install._

### 3. Upgrade for individual plugins
```sh
pkg update -f -r guru-repo-blockyui #or name as appropriate
pkg upgrade -n -r guru-repo-blockyui os-blocky-ui-guru #or name as appropriate
pkg upgrade -r guru-repo-blockyui os-blocky-ui-guru #or name as appropriate
```

### 4. Remove individual plugins
```sh
pkg delete os-blocky-ui-guru #or name as appropriate
rm /usr/local/etc/pkg/repos/guru-repo-blockyui.conf #or name as appropriate
```

---

## Plugins
#### BlockyUI Instructions
Blocky UI is a companion web interface for Blocky DNS. The plugin manages the upstream executable, its service and application updates. [Upstream project](https://github.com/GabeDuarteM/blocky-ui).
Review the configuration at `/usr/local/bin/blocky-ui.yml` before enabling the service under Services > Blocky UI.
The application executable and local configuration may be retained by the plugin's uninstall procedure.

---

#### Compatibility and trust
Check `pkg config ABI` before installing. ABI matching alone does not establish compatibility with every OPNsense release. These repositories are unsigned, provided over HTTPS, and are not official OPNsense repositories. Install only if you trust the maintainer; keep official OPNsense repositories enabled.

[Hosted repository](https://gspannu.github.io/OPNsense-repos/) | [GitHub project](https://github.com/gspannu/OPNsense-repos)
