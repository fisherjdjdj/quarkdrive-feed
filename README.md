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

WebDAV here is plain HTTP with basic auth, so the password is the only thing standing
between the network and your Quark drive. **With no password set the service binds to
`127.0.0.1` only**, so nothing outside the router can reach it — the panel shows a
warning until you set one. Once a password is set it listens on `0.0.0.0`.

Set **Listen on** to `Tailscale only` in the panel if you want the share reachable
exclusively over the tailnet — then the plain-HTTP password never crosses your LAN.
`Every interface` forces `0.0.0.0` even without a password (not recommended).

## Layout

| file | what |
|---|---|
| `packages.adb` | signed repository index |
| `quarkdrive-webdav-<ver>-r<n>.apk` | backend (Rust, static musl, aarch64) |
| `luci-app-quarkdrive-<ver>-r<n>.apk` | LuCI panel |
| `quarkdrive.rsa.pub` | the key that signed both packages and the index |

Source of truth for these builds: the `quarkdrive-openwrt` project on this machine.
