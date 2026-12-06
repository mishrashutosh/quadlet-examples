This repo contains example quadlet files to host web apps like WordPress and FreshRSS via rootful Podman. These quadlets are not production ready, but they are not far-off. They should be good to go by adding some healthchecks and resource management.

Quadlet examples are in app-specific directories. They should be placed in `/etc/containers/systemd` on your server.

I use Caddy as the reverse proxy and web server. Example Caddyfile is provided.

Podman works best on RedHat-aligned Linux distros (Alma, Rocky, RHEL, CentOS Stream, Fedora, etc), but it'll run just fine on openSUSE, Debian, Ubuntu, Arch, etc. SELinux mount labels (Z,z) will be ignored on systems not running SELinux. Podman 5.6+ is required for some quadlet features used in these examples.

Official documentation for Podman quadlets: https://docs.podman.io/en/stable/markdown/podman-systemd.unit.5.html

#### Notes

1. My examples use rootful Podman with automatic namespace isolation where feasible (`UserNS=auto`). Rootful containers generally have better performance and fewer limitations than rootless containers. They can be pretty much as secure, if not more, when created with isolated namespaces. Automatic namespace isolation requires that the user name `containers` be specified in the `/etc/subuid` and `/etc/subgid` files, with an unused range of subordinate user IDs that Podman containers are allowed to allocate. Example: `containers:2147483647:2147483648`. The user `containers` should be present on host.

```
    $ grep containers /etc/subuid /etc/subgid
    containers:2147483647:2147483648
    containers:2147483647:2147483648
```

```
    $ sudo useradd --no-create-home --shell /usr/sbin/nologin containers
```

2. I use templates for better management of container apps/sites of the same application type. Drop-ins can be used for container-specific configuration. Check `wp-app@example2.com.container.d` in the `wordpress` directory.

3. Podman can automatically pull updated images and recreate containers. Enable `podman-auto-update.timer` for this to work.

    `$ systemctl enable --now podman-auto-update.timer`
