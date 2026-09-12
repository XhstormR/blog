---
title: Lima
date: 2026-04-21T14:13:05+08:00
author: XhstormR
tags:
    -
---

<!--more-->

> https://github.com/lima-vm/lima
>
> https://github.com/containers/podman
>
> https://github.com/docker/cli

## Lima VM + Podman Runtime + Docker CLI

```bash
limactl create --name=default template:podman
limactl edit --mount-writable # Make all mounts writable
limactl edit --mount '/Users/leo/Documents/IdeaProjects:w'
limactl start default
limactl ls

export DOCKER_HOST=unix:///Users/leo/.lima/default/sock/podman.sock
docker info
docker ps -a

docker run -it -v '/Users/leo/Documents/IdeaProjects:/work' -w /work sina.dev/library/fedora:latest bash
```

## 透明代理容器网络

### 虚拟机 (Guest)

```yaml {title="lima.yaml" lineNos=inline}
provision:
    - mode: system
      file: "{{.Dir}}/sing-box/tun-provisioning.sh"

mounts:
    - location: "{{.Dir}}/sing-box"
      mountPoint: /var/lib/sing-box
```

```bash {title="sing-box/tun-provisioning.sh" lineNos=inline}
#!/bin/bash
set -eux -o pipefail

export PATH="~/.pixi/bin:$PATH"

if ! dnf list --installed terra-release >/dev/null 2>&1; then
    dnf install -y --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release

    echo "terra-release added"
fi

if ! command -v sing-box >/dev/null 2>&1; then
    dnf install -y pixi
    pixi global install sing-box

    echo "sing-box installed"
fi

if ! systemctl is-active --quiet sing-box; then
    chcon -t bin_t `type -P sing-box` # SELinux Enforcing
    systemd-run --unit=sing-box `type -P sing-box` run -c config.json -D /var/lib/sing-box
    systemctl status sing-box

    echo "sing-box started"
fi
```

```json {title="sing-box/config.json" lineNos=inline}
{
    "log": {
        "level": "info"
    },
    "inbounds": [
        {
            "type": "tun", // 透明代理
            "address": ["172.19.0.1/30"],
            "auto_route": true,
            "strict_route": true
        }
    ],
    "outbounds": [
        {
            "tag": "自选",
            "type": "socks",
            "server": "host.lima.internal",
            "server_port": 1080,
            "domain_resolver": "dns-local" // 用于本地解析 outbound.server 的域名 host.lima.internal，防止解析死循环
        },
        {
            "tag": "直连",
            "type": "direct"
        }
    ],
    "dns": {
        "strategy": "ipv4_only",
        "servers": [
            {
                "tag": "dns-remote",
                "type": "https",
                "server": "9.9.9.9",
                "detour": "自选"
            },
            {
                "tag": "dns-local",
                "type": "local"
            }
        ]
    },
    "route": {
        "find_process": true,
        "auto_detect_interface": true,
        "default_domain_resolver": "dns-remote",
        "rules": [
            {
                "action": "sniff"
            },
            {
                "protocol": "dns",
                "action": "hijack-dns"
            },
            {
                "ip_is_private": true,
                "outbound": "直连"
            }
        ]
    }
}
```

### 宿主机 (Host)

```json {title="config.json" lineNos=inline}
{
    "inbounds": [
        {
            "type": "mixed", // SOCKS5 HTTP 代理
            "listen": "127.0.0.1",
            "listen_port": 1080,
            "set_system_proxy": false
        }
    ]
}
```

## smolvm

- https://github.com/smol-machines/smolvm/releases/latest
- https://smolmachines.com/docs/local

```bash
smolvm machine run --net --image sina.dev/library/fedora:latest -it --oci-cache -- bash
```

## BoxLite

- https://github.com/boxlite-ai/boxlite/releases/latest
- https://docs.boxlite.ai/reference/cli

```bash
boxlite info
boxlite images
boxlite ps -a

boxlite run --rm sina.dev/library/fedora:latest -- echo "hello from boxlite"
```

## kern

只支持 Linux 宿主机，可以运行在 Lima VM 中。

- https://github.com/getkern/kern
- https://github.com/getpaseo/paseo/blob/main/docker/docker-compose.example.yml

```bash
kern info
kern ps -a
kern images
kern stats
kern history
kern prune
kern doctor
kern top

kern box --net --image sina.dev/library/fedora:latest -it --verbose -- bash

kern compose docker-compose.yml up
kern compose docker-compose.yml stop
```

## kiri

- https://github.com/libracoder/kiri

```bash
sudo env KIRI_SOCKET=/run/kiri/docker.sock KIRI_SOCKET_GROUP=kiri HOME=/var/lib/kiri-daemon /home/leo/.pixi/bin/kiri daemon
docker context create kiri --docker host=unix:///run/kiri/docker.sock && docker context use kiri
kiri info
```

## Microsandbox

全平台支持，可以运行在 Lima VM 中（需要开启嵌套虚拟化），与 krun 冲突。

- https://github.com/superradcompany/microsandbox

```bash
# 启用嵌套虚拟化
limactl start --set '.nestedVirtualization=true' default

docker volume create microsandbox-data
docker run --rm -it \
  --device /dev/kvm \
  --volume microsandbox-data:/root/.microsandbox \
  ghcr.io/superradcompany/microsandbox:latest \
  doctor
docker run --rm -it \
  --device /dev/kvm \
  --volume microsandbox-data:/root/.microsandbox \
  ghcr.io/superradcompany/microsandbox:latest \
  images
docker run --rm -it \
  --device /dev/kvm \
  --volume microsandbox-data:/root/.microsandbox \
  ghcr.io/superradcompany/microsandbox:latest \
  ps -a

docker run --rm -it \
  --device /dev/kvm \
  --volume microsandbox-data:/root/.microsandbox \
  ghcr.io/superradcompany/microsandbox:latest \
  run sina.dev/library/fedora:latest --name my-sandbox --replace -- \
  bash

docker volume rm microsandbox-data
```

## krun（推荐）

只支持 Linux 宿主机，可以运行在 Lima VM 中（需要开启嵌套虚拟化），与 podman 搭配使用。

- https://github.com/containers/crun
    - https://github.com/libkrun/libkrun
- https://packages.fedoraproject.org/pkgs/crun/crun-krun/
- https://packages.fedoraproject.org/pkgs/podman/podmansh/

```bash
# 启用嵌套虚拟化
limactl start --set '.nestedVirtualization=true' default
----
sudo dnf -y install crun-krun
```

```toml {title="~/.config/containers/containers.conf" lineNos=inline}
[engine]
runtime = "krun"

[engine.runtimes]
crun = ["/usr/bin/crun"] # 更快 (共享 Linux 宿主机的内核)
krun = ["/usr/bin/krun"] # 更安全 (依赖 KVM，基于 libkrun，运行 microVM)
```

## Kata Containers

[只支持 docker，不支持 podman。](https://github.com/kata-containers/kata-containers/issues/722)

- https://github.com/kata-containers/kata-containers/releases/latest
- https://github.com/kata-containers/kata-containers/blob/main/docs/installation.md

### Firecracker

- https://github.com/firecracker-microvm/firecracker/releases/latest
- https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-use-kata-containers-with-firecracker.md

```
Docker  ── 高层引擎，管镜像/生命周期
 │
 ▼
Kata runtime  ── 读配置，选定 hypervisor
 │
 ▼
Firecracker  ── 创建 microVM
 │
 ▼
microVM  ── 独立内核 + kata-agent
 │
 ▼
container (Untrusted)
```

## Reference

- https://github.com/lima-vm/lima/blob/master/templates/default.yaml
- https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/network/user.md
- Fedora Extra Packages
    - https://rpmfusion.org
    - https://github.com/terrapkg/packages
        - https://repos.fyralabs.com/terrarawhide
