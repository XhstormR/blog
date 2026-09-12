---
title: sing-box
date: 2024-02-04T19:16:34+08:00
author: XhstormR
tags:
    -
---

<!--more-->

> https://github.com/SagerNet/sing-box
>
> https://sing-box.sagernet.org/zh/configuration/
>
> https://sing-box-dashboard.sagernet.org
>
> https://metacubex.github.io/metacubexd/

Note: `rules` 中的规则越靠前（上），优先级就越高。

```json
{
    "$schema": "https://sing-box.sagernet.org/schema.json",
    "log": {
        "level": "info"
    },
    "inbounds": [
        {
            "type": "tun", // 透明代理
            "address": ["172.19.0.1/30"],
            "auto_route": true,
            "strict_route": true
        },
        {
            "type": "mixed", // SOCKS5 HTTP 代理
            "listen": "127.0.0.1",
            "listen_port": 1080,
            "set_system_proxy": true
        },
        {
            "type": "direct",
            "listen": "127.0.0.1",
            "listen_port": 53 // 对外提供 DNS（域名解析服务）
        }
    ],
    "outbounds": [
        {
            "tag": "自选",
            "type": "selector",
            "default": "东京",
            "outbounds": [
                "香港2024-1",
                "香港2024-2",
                "台湾2024-1",
                "首尔",
                "东京",
                "洛杉矶",
                "悉尼",
                "墨尔本",
                "法兰克福",
                "巴林",
                "德里",
                "孟买1",
                "孟买2",
                "雅加达",
                "自动"
            ]
        },
        {
            "tag": "自动",
            "type": "urltest",
            "url": "https://www.youtube.com/robots.txt",
            "interval": "2m",
            "outbounds": [
                "香港2024-1",
                "香港2024-2",
                "台湾2024-1",
                "首尔",
                "东京",
                "洛杉矶",
                "悉尼",
                "墨尔本",
                "法兰克福",
                "巴林",
                "德里",
                "孟买1",
                "孟买2",
                "雅加达"
            ]
        },
        {
            "tag": "香港2024-1",
            "type": "trojan",
            "password": "123456",
            "server": "liads.wsone.icu",
            "server_port": 443,
            "tls": {
                "enabled": true,
                "server_name": "liads.wsone.icu",
                "insecure": true,
                "utls": {
                    "enabled": true,
                    "fingerprint": "firefox"
                }
            }
        },
        {
            "tag": "直连",
            "type": "direct"
        }
    ],
    "http_clients": [
        {
            "tag": "default",
            "detour": "自选"
        }
    ],
    "dns": {
        "strategy": "ipv4_only",
        "optimistic": true,
        "servers": [
            {
                "tag": "dns-remote",
                "type": "https",
                "server": "9.9.9.9",
                "detour": "自选"
            },
            {
                "tag": "dns-local",
                "type": "https",
                "server": "223.5.5.5"
            }
        ],
        "rules": [
            {
                "clash_mode": "Direct",
                "server": "dns-local"
            },
            {
                "clash_mode": "Global",
                "server": "dns-remote"
            },
            {
                "domain": ["services.googleapis.cn"], // Google Play 应用更新
                "server": "dns-remote"
            },
            {
                "rule_set": ["geosite-category-ads-all", "adguard"],
                "action": "reject"
            },
            {
                "rule_set": "geosite-cn",
                "server": "dns-local"
            }
        ]
    },
    "route": {
        "find_process": true,
        "find_neighbor": true,
        "auto_detect_interface": true,
        "default_domain_resolver": "dns-local",
        "rules": [
            {
                "action": "sniff"
            },
            {
                "protocol": "dns",
                "action": "hijack-dns"
            },
            {
                "clash_mode": "Direct",
                "outbound": "直连"
            },
            {
                "clash_mode": "Global",
                "outbound": "自选"
            },
            {
                "ip_is_private": true,
                "outbound": "直连"
            },
            {
                "domain": ["services.googleapis.cn"], // Google Play 应用更新
                "outbound": "自选"
            },
            {
                "rule_set": ["geosite-category-ads-all", "adguard"],
                "action": "reject"
            },
            {
                "rule_set": [
                    "geoip-cn",
                    "geosite-cn",
                    "geosite-tld-cn",
                    "geosite-category-netdisk-cn",
                    "geosite-category-game-platforms-download",
                    "geosite-category-companies@cn",
                    "geosite-category-entertainment@cn",
                    "geosite-connectivity-check",
                    "geosite-private"
                ],
                "outbound": "直连"
            }
        ],
        "rule_set": [
            {
                "tag": "geoip-cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs"
            },
            {
                "tag": "geosite-cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-cn.srs"
            },
            {
                "tag": "geosite-tld-cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-tld-cn.srs"
            },
            {
                "tag": "geosite-category-netdisk-cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-netdisk-cn.srs"
            },
            {
                "tag": "geosite-category-companies@cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-companies@cn.srs"
            },
            {
                "tag": "geosite-category-entertainment@cn",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-entertainment@cn.srs"
            },
            {
                "tag": "geosite-category-game-platforms-download",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-game-platforms-download.srs"
            },
            {
                "tag": "geosite-category-ads-all",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-ads-all.srs"
            },
            {
                "tag": "geosite-connectivity-check",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-connectivity-check.srs"
            },
            {
                "tag": "geosite-private",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-private.srs"
            },
            {
                "tag": "adguard",
                "type": "remote",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/senshinya/singbox_ruleset/refs/heads/main/rule/AdGuardSDNSFilter/AdGuardSDNSFilter.srs"
            }
        ]
    },
    "services": [
        {
            "type": "api",
            "listen": "127.0.0.1",
            "listen_port": 9091,
            "secret": "123456"
        }
    ],
    "experimental": {
        "cache_file": {
            "enabled": true,
            "store_dns": true
        },
        "clash_api": {
            "external_controller": "127.0.0.1:9090",
            "secret": "123456",
            "access_control_allow_origin": [
                "https://yacd.haishan.me",
                "https://yacd.metacubex.one",
                "https://metacubex.github.io",
                "https://metacubexd.pages.dev"
            ]
        }
    }
}
```

```bash
sing-box api --url 127.0.0.1:9091 --secret 123456 mode list
sing-box api --url 127.0.0.1:9091 --secret 123456 connection list
```

```bash
curl -fs -H "Authorization: Bearer 123456" http://127.0.0.1:9090/configs | jq '{"mode", "mode-list"}'
```

## OpenConnect Client (GlobalProtect)

- https://sing-box.sagernet.org/zh/configuration/endpoint/openconnect/
- https://gitlab.com/openconnect/openconnect/-/blob/master/trojans/hipreport.sh
- Host Information Profile (HIP): `/Library/Logs/PaloAltoNetworks/GlobalProtect/pan_gp_hrpt.xml`

{{< details summary="config.json" >}}

```enc {title="config.json" format=json}
-----BEGIN AGE ENCRYPTED FILE-----
YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IHNjcnlwdCB1WDdOR2tJeGlTbzdmS2tI
MVlOM21RIDE4CmhmMDlDejZQWUxRbEtkK0txck9uQWRUcC92bWpWSEZ5THlaYUVF
aFgyaGsKLS0tIFEyNFVkSmNIdGRCVjRSMnMvcnJnRzdSbUVEZ1JoNENIRDBhVGdE
RmYzelUKlVYawUPWaqIJK1C1eFFhd1o+01F2c3bU4s1/LHDP8MzdFZ31ao9n6vHd
iiHG86EKglYpbKPUcnFL77lc23/D/eOKEwEVvNlabX09hVLxSJoW9TCyJyPTeex/
C5P6k/IYP7+hupdR1XDjzj/R54p38Z5shTikT7e3KmeL/LR3iGQJdqHtJ3RZJzoa
FM8oe4co4ci8QtGEgJ8q/c5E3QHnSE54r2OCOuODwm7Q2PLKgo7JZsUCR9qHhbnL
SvHNRpdtSateAImVL9tkzhSMqATJ0jAlB1Mv4xVRWiBbMNMpjBx9KZiqyvoSJ4IH
jVq2XbxG/XfdZsIeG/D7LMjZZUoa/4qGBtuPXg/5q1MgIh9TGwW76vzK/R+2iVV/
0NnWvPcYrMuxjCd8w7hmirknGQt48FDbX+HA/UI2BPEwQrSIeMOb1inPqbEUBcZi
gcvg0bA+nwWvGTJ0aLnNXH0i9kXplGvFmhfiKJeL/nvsxrhv4tec/aqMXS2e4Keq
6z5a48cGsh+A+K/sdfPXpPX7lAe6zqLJbt4Yh8LjWWLNpwQ+ZWZBGWYUvahpUQj6
2UNGvcEwYCRbhVYBzkBfsb2K9uMQXnB5X3OdCwLQ6zWVPBKYK7O1TCH7GZmWJM42
sEwcC/q43+znPoq4ggbEMD9jDPwb4zOVmjSvQbm/PSa0uAdL8t6C7S3ja2hQVgwc
NoldkhKZiW4vZF8MOsKLRhakfS7u7xUKiuLybX5BjEj1pBVmXsHq/NT67D9pO0hQ
vhtiSKC8kYTJTHRBMqiFrqo6xUO/z60UGNzMw9UqQrlkn0ERjDt/DRLtRPMDxLYG
+ucGvDGy6Avep9JNyV2N5ZwQe045w6bYLqMPbrPNvIMiingj9So8pU6Np+TtL5az
PHUoqLUKItWHyeNCuYbttpkm5Be99DzLINP+Xx66fIcwNE3fLod04Z0ZEwHBRnvL
ut1qqawnnIYGNg14qKtKDF/yZm8YGjlhgxEg10Egr6Moee7mI4vxbPYuZvG0n7+d
fqhdvjx3p/dzfoXn3Gyx8N2GNgUQFHZdMOxcVPJ1tFoTCebqy9Zl3aN3iyl5eBll
ht05FN+PpnzQ8hCT8j37N4liBcatSL+fxrEdzjXX0Qg0Pdw2JoIjwT0lugWvs0wN
syQBXnXgb235DHqIo8szXVdUOycw3Wyx5/hZLXM3qhW6uI6bXulaARDm/3XtGpPB
vlMb2GvFrUa8Y/DH4tmOqznBKVWCn0VWujRyYehmasctanz4Uqdkr1iJ1ijccUX+
VgG76j2Zd9U45UZJeipEFb3x+mvouFGcECzxPL0bcAam0188EXf1Y1UPimJjvIIV
snzfMLRqe1Cak7+BpaYNXZOdIrfrjgZcv5hktThDqeVWpFIR0P+5e03/OZmERe3A
p7SLaYC44arOf1TmlN2+ro5CaBB34HVXS+kQfsLdzRcHleYRoa+OAjtWXDLSQrsg
+YKB+0WSTHf7Q0To/xtgv3geSIMHj3rIAIA3KGpsUL7CQFq8DiyQN8svxe+G56j2
0zsKknOk+5JPzqtBnmVGNRQ463n4axzoNynh8K+giCZsurSkmPSM/MOJuC2xOLpX
tL6uT7m3xiZfBjBdvvsJboTL/8urkW93FsIV1hTxbDssoy3BXYTqS55t6riUTkQe
Kcct+iku/FQukjSCXYzyn9qPGagLACrzVCYKkqhRrB3NMooLPCPD1cOtJr4+yYvV
z/4yQ8DwOcoJ52PXUgJfbuHMUuXURmJWH8ENMu2GeEq5SStdMBIoT6z32YDl5PoB
ah5UoVfvlJOPRv/+6Eb3/LmKZI0QANIccTZJDM4eJmMMHEDl9Yg7edF+BEC/Pu6t
/2xQcM/fJllgYkAXtt8KPK1SwsCbo08bEtSuzAA8GtjP6MeqB83T2Bog8mrenbyS
qJIX69zB05CeglT+3gPVuQw4We7LM1+EBPSkmZBtPwVeTyXo+f4pMv7+H5knFxNx
sq3a5eQhDrn/RT4T+DdWODH2nswzP5KEGx9duHf5Vo307kjREfd5PKwqVfvVFTGf
Dbwfbj8tJ9G/jwUFc8u6ucf02BB9e8+OeGNRP1bgn0ZCHZmHPd6Lhgc0rqZfyTBv
AmYIPQa8G1h+Q6e5yNBpJMNwcH7VSxWdHMe+K/RL2fAT97HCkGth8+GxoBUsrsgL
K7LTi1PGeLTEQhqitSH7tH5t3zBkugxRsTW9ENLLeRHtvOeLwxsqzloZiLAkJV7o
ZRsXv7GNt/hTG7Wt/i8kDPqB/BwpkKeEeReBQB2YIvzZR16o
-----END AGE ENCRYPTED FILE-----
```

{{< /details >}}

{{< details summary="hipreport.sh" >}}

```enc {title="hipreport.sh" format=bash}
-----BEGIN AGE ENCRYPTED FILE-----
YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IHNjcnlwdCAwQUtnZlc5cXk5NW9BUENS
RUNaMmNnIDE4CktKZU9XV292ZFZUSGQwSUx6OTAralhCRXgvOE45MWZMV0NGOG1x
SHJBQnMKLS0tIEFlMEx5clM0K3pwelAzOUp0Rng2VnE0aVkrK2FwSzh5UkZhUThQ
d01lOTQKpvRZRTbs7sK9362MCXFc6Ix9fbx7xSKG1b6r3cw1zTLT6GPivnCqRD9i
vLk8Nx4rL1Wqs2RLOHibf/uCbXhOJFFK+O2MeJC8knih1MGx2PQl9XBbsDvDzJ9l
0fpvXLCP/ig4eRWg/ZHwStyvJjK30yfT0oxoGDv2foW6OTUcnflIMlOz2YdiJIYE
WOHQSuLNM4vX48EqMycoN71QsJhRB50IgM5S0TuYOA6M/XH3sGN035qsCt9HZIcQ
7kaNGxw8Kqd8SKhVDSuAOoStV7DS4L4J/6ZIfWDd167s+fnn2GPSmlpam1uK1hNX
IKwc8FlVKO0Z0fvs5B5137sPqn12C3xboBC0+r1hOXGIGM5Bk1MJpJzws6kBhLAQ
P0k3KO4fMqY4z0rWyyut+226ztMD2Bd2nG7PUK98fU2ExYvPDkmPMiQnLtrikCke
xeVjah5u0LBuMk2wazpHO0gGS4R0WZddl8W377gM49D+ONnvmLy86fla9O81fCVC
co3yh3WC9XmKiH2V61hDO0AJ5gZ12wy4Y2ERu5wYQw+xBFPrT7I5mfWysSZv1fS0
rGKvaAT3uwWeM3Ss+ErbWB9lV/YaN73QTY7QliffuVmjy0hamhDBz4h2B9wH1AX+
c9nfm5yxxIaEn8nmo2dXwN/S61FPILI5gYOLMGKSF5ueXJHItfM03NvjuMzZIDuT
J45MUeoO3K1LRv6elLDOyiVtfpIXxXbsD2TOa/C/z3jF1U6NEkbZLUXLOGVsXuX0
g+GV0ZaTd/Bv+ouKUQtrlb97GnOLpRFH51BTJYrMi/0yN2ma7pxFsLi1ligxpy52
vOb2kQF/1fkkVVyp3Rvbvuflc1OsLvblAvYeXWv03Sy+KWBji+Pv/WtN0H+dDv4G
iXVAvL4U7MC7hd3h+11UCaOBb/jwU0ggwc3DbafA2qkZ0W+wahnhZVsFVPp7qk5U
nBEWUHhpJjzNOSQb7F+B4NmKarapfk4nli5oObEn1zJjRmngKQK+t8Ln5CCBLkHU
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
-----END AGE ENCRYPTED FILE-----
```

{{< /details >}}

## Mac App Sandbox 白名单路径 (application.sb)

```
/Applications/sing-box.app/  -  io.nekohasekai.sfamt  -  com.apple.security.app-sandbox
/Library/Application Support/<任意子目录>/  <- 首选
~/Library/Application Scripts/group.io.nekohasekai.sfamt/
~/Library/Application Scripts/io.nekohasekai.sfamt/
~/Library/Application Scripts/io.nekohasekai.sfamt.extension/
```

## Age

- https://github.com/FiloSottile/age

```bash
age --encrypt --passphrase --armor -o 123.txt.age 123.txt
age --decrypt -o 123.txt 123.txt.age
```

## GFW

VLESS + TCP + Vision + REALITY + uTLS

### 客户端

```json
{
    "outbounds": [
        {
            "type": "vless",
            "tag": "vless-out",
            "server": "123.123.123.123",
            "server_port": 443,
            "uuid": "ae7b7438-c301-4f92-a811-7d99a93687fe",
            "flow": "xtls-rprx-vision",
            "tls": {
                "enabled": true,
                "server_name": "www.amazon.com",
                "utls": {
                    "enabled": true,
                    "fingerprint": "chrome"
                },
                "reality": {
                    "enabled": true,
                    "public_key": "rWPv_aytx2FsV1QWEo5CNUBAcbSZWzZS_SsNLAwQ5CE",
                    "short_id": "919a8ee8d7a10b10"
                }
            }
            // Vision 流控与 Mux 多路复用互斥
            // "multiplex": {
            //     "enabled": true,
            //     "padding": true
            // }
        }
    ]
}
```

### 服务端

Fedora CoreOS

```json {title="/var/home/core/sing-box/config.json" lineNos=inline}
{
    "$schema": "https://sing-box.sagernet.org/schema.json",
    "log": {
        "level": "info"
    },
    "inbounds": [
        {
            "type": "vless",
            "tag": "vless-in",
            "listen": "::",
            "listen_port": 443,
            "users": [
                {
                    "uuid": "ae7b7438-c301-4f92-a811-7d99a93687fe",
                    "flow": "xtls-rprx-vision"
                }
            ],
            "tls": {
                "enabled": true,
                "server_name": "www.amazon.com",
                "reality": {
                    "enabled": true,
                    "handshake": {
                        "server": "www.amazon.com",
                        "server_port": 443
                    },
                    "private_key": "IEwd22CZAEF4q3IxmrlidPaBri5dsKFG8PSfxuQEL08",
                    "short_id": ["919a8ee8d7a10b10"],
                    "max_time_difference": "1m"
                }
            }
            // "multiplex": {
            //     "enabled": true,
            //     "padding": true
            // }
        }
    ],
    "outbounds": [
        {
            "tag": "直连",
            "type": "direct"
        }
    ]
}
```

```bash
sudo systemctl enable --now docker

docker run --detach --replace \
    --name=sing-box \
    --restart=always \
    --publish 443:443 \
    --volume /var/home/core/sing-box/:/etc/sing-box/:ro,z \
    ghcr.io/sagernet/sing-box:latest \
    -D /var/lib/sing-box \
    -C /etc/sing-box/ run
```

```bash
sing-box generate uuid
sing-box generate rand 8 --hex
sing-box generate reality-keypair
```

## Reference

- 规则集
    - https://github.com/v2fly/domain-list-community
    - https://github.com/MetaCubeX/meta-rules-dat
- https://github.com/MetaCubeX/metacubexd
