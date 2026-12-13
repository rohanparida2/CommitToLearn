# Module 1: Linux Families

| Family | Examples | Package tools | Good for |
|---|---|---|---|
| Red Hat | RHEL, CentOS Stream, Fedora, Oracle Linux | `rpm`, `dnf`, `yum` | Enterprise servers |
| SUSE | SLES, openSUSE | `rpm`, `zypper`, YaST | Enterprise administration |
| Debian | Debian, Ubuntu, Mint | `dpkg`, `apt` | Desktops, servers, cloud |

- Fedora is the testing ground for RHEL.
- **Upstream/downstream:** upstream is the source a distro builds on, e.g. Debian → Ubuntu → Mint.
- **LTS vs rolling release** *(extra)*: LTS favours stability and long support; rolling releases update continuously.
- **Other distros** *(extra)*: Arch, Gentoo, Alpine. Android also uses the Linux kernel.
- **CentOS update** *(extra)*: CentOS Linux is discontinued; Rocky Linux and AlmaLinux are popular alternatives.
- Check your distro: `cat /etc/os-release`

---

[Overview](Overview.md) | [Next →](02-Philosophy-and-Concepts.md)
