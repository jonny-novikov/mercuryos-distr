# MercuryOS: downloads

The [releases](https://github.com/jonny-novikov/mercuryos-distr/releases) of this repository hold MercuryOS ready to run. Nothing has to be compiled.

| What | For | Version |
|---|---|---|
| **MercuryOS Core** | The engine without a window, on V8, with its drivers: for scripts, for agents over MCP, DevTools protocol, WebDriver, and a library for C. Tests, scripts and agents on a computer without a screen or a graphics card | [2026.12.26](https://github.com/jonny-novikov/mercuryos-distr/releases/tag/2026.12.26), Linux x86-64 and Mac with Apple Silicon |
| **MX Browser** for a Mac | The browser for people and their agents | [2026.12.26](https://github.com/jonny-novikov/mercuryos-distr/releases/tag/2026.12.26), Apple Silicon |
| **MX Browser** for Linux | MercuryOS's Chromium with its headless shell and chromedriver, also in the place of a computer's own Chromium | [156.0.8078.164-1](https://github.com/jonny-novikov/mercuryos-distr/releases/tag/mx-browser-156.0.8078.164-1), x64 |

## In a cloud session or a container

The engine, on Ubuntu 22.04, Debian 12 or newer:

```sh
V=2026.12.26
curl -fLO https://github.com/jonny-novikov/mercuryos-distr/releases/download/$V/mercuryos-$V-linux-x64.tar.gz
tar -xzf mercuryos-$V-linux-x64.tar.gz
export PATH="$PWD/mercuryos-$V-linux-x64/bin:$PATH"
mercuryos check
```

MX Browser in the place of the Chromium that the image brings. It is pinned to Chromium 156.0.8078.164, of the Extended Stable line,
which gets security fixes, as of 24 December 2026:

```sh
V=156.0.8078.164-1
curl -fLO https://github.com/jonny-novikov/mercuryos-distr/releases/download/mx-browser-$V/mx-browser-$V-linux-x64.tar.gz
tar -xzf mx-browser-$V-linux-x64.tar.gz -C /opt
/opt/mx-browser-$V-linux-x64/bin/mx-browser override   # google-chrome, chromium and Playwright's download start it from now on
/opt/mx-browser-$V-linux-x64/bin/mx-browser restore    # the default ones again
```

## What came is what we made

Each release has the SHA-256 of its files in `SHA256SUMS`. From MX Browser for Linux on it is signed as well, so a script can name a version before it is out:

```sh
printf '%s\n' '-----BEGIN PUBLIC KEY-----' MCowBQYDK2VwAyEA7QiCIolt7lKk6ohQaKZfHhV0HrKWk5Wzv4e7RgK5KA0= '-----END PUBLIC KEY-----' > mercuryos.pem
openssl pkeyutl -verify -pubin -inkey mercuryos.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
```

The licences and notices of everything in an archive are in the archive. There is no source code here.
