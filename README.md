# quarkdrive-feed

OpenWrt apk feed for **quarkdrive-webdav** (Quark Drive over WebDAV) and its LuCI panel
`luci-app-quarkdrive`.

Both packages are built from source with the official OpenWrt 25.12 SDK
(`armsr/armv8`, `aarch64_generic`), then signed; the index `packages.adb` is signed too.

## Install on a router

```sh
# 1. trust our release key
wget -O /etc/apk/keys/quarkdrive.rsa.pub \
  https://fisherjdjdj.github.io/quarkdrive-feed/quarkdrive.rsa.pub

# 2. add the feed (must point at packages.adb, not at the directory)
echo "https://fisherjdjdj.github.io/quarkdrive-feed/packages.adb" \
  > /etc/apk/repositories.d/99-quarkdrive.list

# 3. install
apk update
apk add luci-app-quarkdrive     # pulls quarkdrive-webdav automatically
```

Then open **LuCI → Services → Quark WebDAV**, paste your pan.quark.cn Cookie, set a
password, and mount the share at `http://<router>:5344/`.

## Security note

The service listens on `0.0.0.0` with HTTP basic auth. **Always set a password** — an
empty password leaves the share open to your whole LAN (and to Tailscale, if enabled).

## Layout

| file | what |
|---|---|
| `packages.adb` | signed repository index |
| `quarkdrive-webdav-<ver>-r1.apk` | backend (Rust, static musl, aarch64) |
| `luci-app-quarkdrive-<ver>-r1.apk` | LuCI panel |
| `quarkdrive.rsa.pub` | the key that signed both packages and the index |

Source of truth for these builds: the `quarkdrive-openwrt` project on this machine.
