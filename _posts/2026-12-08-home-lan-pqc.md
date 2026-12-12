---
title: Auditing a Home LAN for Post-Quantum Cryptography
tags: home
---

Early December 2026 brought a burst of post-quantum news. The
[NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
asks organizations to push toward post-quantum cryptography (PQC) now, and
[nine technology companies](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
urge the same. I spent a day auditing my home LAN against that advice. This post
is the checklist I ended up with: what to check, the commands that check it, and
what I found on 7 and 8 December 2026.

## What To Look For

A large quantum computer running
[Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) breaks RSA,
Diffie-Hellman, and elliptic-curve cryptography. Symmetric ciphers such as AES
and hashes such as SHA-256 and SHA-384 stay safe.

Two uses of public-key cryptography matter, and they age differently:

- **Key exchange** agrees the symmetric keys for a session. An attacker can
  record the traffic today and decrypt it once the quantum computer exists. This
  is ["harvest now, decrypt later"](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later).
- **Signatures** prove identity. An attacker must forge a signature live, so the
  threat starts only when the quantum computer exists.

So the audit question is: does each connection on the LAN use a post-quantum key
exchange? Today that means a hybrid exchange, which pairs a classical algorithm
with a post-quantum one such as [ML-KEM](https://en.wikipedia.org/wiki/ML-KEM) or
NTRU Prime. If either half holds, the session keys stay secret. WireGuard has no
hybrid; a secret pre-shared key mixed into its handshake protects it instead, as
long as the key was shared out of band. The names to look for:

| Protocol  | Post-quantum protection                                                                 | Classical, exposed                        |
| --------- | --------------------------------------------------------------------------------------- | ----------------------------------------- |
| TLS 1.3   | `X25519MLKEM768`                                                                        | `X25519`, `P-256`, `P-384`                |
| SSH       | `mlkem768x25519-sha256`, `sntrup761x25519-sha512`, `sntrup761x25519-sha512@openssh.com` | `curve25519-sha256`, `ecdh-sha2-nistp256` |
| WireGuard | Curve25519 plus a `PresharedKey`                                                        | Curve25519 alone                          |

Mosca's inequality, as the
[Bitsight guide](https://www.bitsight.com/blog/post-quantum-cryptography-migration-guide)
puts it, sets the urgency. Let X be the years the data must stay secret, Y the
years the migration takes, and Z the years until a quantum computer can break the
key exchange. The data is exposed when X + Y is greater than Z. Family photos on
the NAS have a large X.

## The Inventory

My home LAN has these devices:

| Device                  | Runs            | Admin access             |
| ----------------------- | --------------- | ------------------------ |
| Gateway                 | pfSense         | HTTPS, SSH               |
| Two Wi-Fi access points | UniFi           | HTTPS on port 8080, SSH  |
| Two switches            | UniFi           | SSH                      |
| Hypervisor              | Proxmox VE      | HTTPS on port 8006, SSH  |
| NAS                     | TrueNAS         | HTTPS, SSH               |
| NAS VM                  | XigmaNAS        | HTTPS, SSH               |
| Home automation VM      | Home Assistant  | Web UI on port 8123, SSH |
| Workstation             | Linux Mint 22.3 | SSH                      |
| Laptop                  | macOS 26        | n/a                      |

Each connection to them is a check, and so is everything that leaves the LAN:

1. Web browsers on the laptops and phones.
1. Web servers, both public sites and the admin pages above.
1. SSH to every device.
1. Wi-Fi.
1. The VPN for remote access.
1. Email.

I ran the LAN probes from the Linux Mint workstation, and the hybrid TLS tests
from the Mac. The workstation turned out to be a finding of its own.

## Web Browsers

A current browser offers the hybrid key exchange `X25519MLKEM768` in TLS 1.3 by
default. The connection uses it only when the website supports it too, so the
browser is half of the answer. The other half is the next section.

| Browser                                           | Offers `X25519MLKEM768` by default since          |
| ------------------------------------------------- | ------------------------------------------------- |
| Chrome, and Chromium-based Edge, Brave, and Opera | Chrome 131 (November 2024)                        |
| Firefox desktop                                   | Firefox 132 (October 2024)                        |
| Safari                                            | Safari 26 on macOS 26 and iOS 26 (September 2025) |

Four things can stop a browser from using it:

- **An enterprise policy turns it off.** In Firefox the policy is
  `PostQuantumKeyAgreementEnabled`; open `about:policies` to see it. Chrome and
  Edge up to 146 had a policy of the same name. Chrome and Edge 147 and later
  removed it, so the hybrid cannot be turned off there. A family laptop rarely has
  such a policy; a work laptop on the home Wi-Fi may.
- **A Firefox preference turns it off.** `security.tls.enable_kyber` (TLS over
  TCP) or `network.http.http3.enable_kyber` (HTTP/3) set to false in
  `about:config`.
- **Something terminates TLS in the middle.** An antivirus product with "HTTPS
  scanning", a parental-control filter, or a corporate proxy. The browser then
  negotiates with that product, and the product's onward connection decides the
  key exchange. A site certificate issued by the product's own CA gives it away.
- **The browser is out of date.** Old tablets and smart TVs often are.

### Check The Browser

The quickest check works in any browser. Open
`https://www.cloudflare.com/cdn-cgi/trace` and read the `kex=` line.
`kex=X25519MLKEM768` means the browser negotiated the hybrid key exchange with
Cloudflare.

In Firefox, also check `about:policies` and the two preferences in
`about:config`. On every browser, check the version on its About page.

On 7 December 2026, a MacBook on macOS 26.7.3 gave these results:

| Browser              | How it ran              | `http=`  | `tls=`    | `kex=`           |
| -------------------- | ----------------------- | -------- | --------- | ---------------- |
| Chrome 159.0.8154.58 | Headless, fresh profile | `http/2` | `TLSv1.3` | `X25519MLKEM768` |
| Firefox 161.0.1      | Headless, fresh profile | `http/3` | `TLSv1.3` | `X25519MLKEM768` |
| Safari 27.2          | Daily-use browser       | `http/3` | `TLSv1.3` | `X25519MLKEM768` |

Firefox and Safari used HTTP/3 over QUIC and still negotiated the hybrid. A
fresh profile skips user preferences, so I also checked the daily Firefox
profile: its `prefs.js` set no key exchange preference.

### If The Browser Is Not Post-Quantum

1. Update the browser, and the OS on phones and tablets.
1. Remove any `PostQuantumKeyAgreementEnabled` policy set to false. In Firefox,
   reset `security.tls.enable_kyber` and `network.http.http3.enable_kyber` to
   their defaults.
1. Turn off HTTPS scanning in the antivirus or filter, or update it to a
   version that offers the hybrid on both sides.

## Web Servers

The key exchange is post-quantum only when both the browser and the server
support `X25519MLKEM768`. On the server side, the component that terminates TLS
decides: a CDN, a load balancer, a reverse proxy, or the web server itself. Its
TLS library sets the ceiling. OpenSSL 3.5 (April 2025) and later offer
`X25519MLKEM768`; earlier versions offer classical groups only.

### Why Certificates Stay Classical

A hybrid key exchange does not make the whole connection post-quantum. The
certificate signatures stay RSA or ECDSA, for three reasons:

- Browsers and operating systems decide which certificate authorities and
  algorithms they trust, and public CAs have no post-quantum certificates to
  issue yet.
- Post-quantum signatures are large. An ECDSA signature is about 64 bytes; an
  ML-DSA signature is a few kilobytes. A TLS handshake carries several of them.
- A signature must be forged live, before its certificate expires. A recorded
  key exchange can be broken years later. So key exchange goes first.

### Check A Website In Chrome

1. Open the website in Chrome 131 or later.
1. Open Developer Tools: Cmd+Option+I on macOS, F12 on Windows and Linux.
1. Open the Privacy and security panel (named Security before Chrome 134). If it
   is hidden, click the `»` overflow arrow.
1. Reload the page.
1. Read the Connection line, for example
   `TLS 1.3, X25519MLKEM768, and AES_128_GCM`.

`X25519MLKEM768` in that line means the hybrid key exchange. `X25519` or `P-256`
means a classical one. For a site behind Cloudflare, `https://{host}/cdn-cgi/trace`
shows the same thing in its `kex=` line.

### Check A Website From The Command Line

Use OpenSSL 3.5 or newer on the client. The `openssl` that ships with macOS is
LibreSSL, so install a current one with Homebrew first.

```bash
openssl version
openssl s_client -connect {host}:{port} -servername {host} </dev/null 2>&1 | \
  grep -E "Negotiated TLS1.3 group|Peer Temp Key"
```

The port is 443 for most sites and for most admin pages; Proxmox uses 8006 and
the UniFi access point 8080.
`Negotiated TLS1.3 group: X25519MLKEM768` means the hybrid key exchange. A
`Peer Temp Key:` line means a classical one. To test the hybrid group alone, add
`-tls1_3 -groups X25519MLKEM768`. Only `Negotiated TLS1.3 group: X25519MLKEM768`
then means the server supports it. `Negotiated TLS1.3 group NID: 0` or a
handshake failure alert means it refused the hybrid. No output at all means the
connection failed, for example a wrong port or a blocked port 25. Rerun without
`grep` to see why. The `-tls1_3` matters: without it, a server that still accepts
TLS 1.2 quietly falls back to a classical exchange.

On 8 December 2026, from a Mac with OpenSSL 4.1.1:

| Site                                                       | Key exchange                                       |
| ---------------------------------------------------------- | -------------------------------------------------- |
| This blog, `asokolsky.github.io`                           | `X25519MLKEM768`                                   |
| `www.google.com`, `www.cloudflare.com`, `en.wikipedia.org` | `X25519MLKEM768`                                   |
| `www.amazon.com`, `www.apple.com`, `www.microsoft.com`     | `X25519MLKEM768`                                   |
| `github.com`                                               | `X25519`, and it refused the hybrid-only handshake |

GitHub Pages serves this blog with the hybrid, while `github.com` itself does
not. GitHub's SSH endpoint does offer a hybrid, as the SSH section shows. One
company, three endpoints, two answers: check each one.

### Web Admin Pages On The LAN

The admin pages on the LAN are web servers too. Their key exchange comes from
the TLS library in the device firmware. On 8 December 2026, from the Mac:

| Device                        | TLS  | Key exchange                 | Certificate                  |
| ----------------------------- | ---- | ---------------------------- | ---------------------------- |
| pfSense gateway               | 1.3  | `X25519MLKEM768`             | Self-signed, RSA 2048        |
| Proxmox VE, port 8006         | 1.3  | `X25519MLKEM768`             | Proxmox cluster CA, RSA 2048 |
| UniFi access point, port 8080 | 1.3  | `X25519`, refused the hybrid | Self-signed, RSA 2048        |
| XigmaNAS                      | 1.3  | `X25519`, refused the hybrid | Self-signed, RSA 2048        |
| TrueNAS                       | 1.3  | `X25519`, refused the hybrid | Self-signed, RSA 2048        |
| Home Assistant, port 8123     | None | Plain HTTP                   | None                         |

The self-signed certificates do not change the key exchange result. None of the
pages accepted `SecP256r1MLKEM768` or `SecP384r1MLKEM1024`, the other two hybrid
groups.

Two results stand out. pfSense and Proxmox offer the hybrid with no
configuration at all, because their TLS libraries are new enough. Home
Assistant serves its UI over plain HTTP, so its logins and data cross the LAN
in clear text today, quantum computer or not. Put it behind TLS first: a
reverse proxy, or its own `ssl_certificate` setting.

The second access point answered on none of the ports I checked, so it has no
result.

### Client TLS Libraries

The client's TLS library matters as much as the server's. The Linux Mint 22.3
workstation ships OpenSSL 3.0.13. From there, every TLS admin page above negotiated
classical `X25519`, including pfSense and Proxmox, because the client offered no
hybrid. Command-line tools, scripts, and anything else that links the system
OpenSSL on that machine are classical today. Browsers are fine: Chrome and
Firefox carry their own TLS libraries.

Check the TLS libraries on each machine, including the copies inside language
runtimes:

```bash
openssl version
python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"
node -p "process.versions.openssl"
```

Python and Node can carry their own OpenSSL, which can differ from the system
one.

### The Linux Mint 22.3 Workstation In Detail

Linux Mint 22.3 "Zena" is built on Ubuntu 24.04 LTS "Noble", and it takes its
system libraries from Ubuntu. Its OpenSSH 9.6 dates from December 2023 and its
OpenSSL 3.0.13 from January 2024, before either project added ML-KEM. On 8
December 2026, the workstation had:

| Component                         | Version                      | Post-quantum key exchange                                        |
| --------------------------------- | ---------------------------- | ---------------------------------------------------------------- |
| Kernel                            | 6.17.0-42-generic            | Not involved                                                     |
| Desktop                           | Cinnamon 6.6.9               | Not involved                                                     |
| OpenSSL (`openssl`, `libssl3t64`) | 3.0.13-0ubuntu3.16           | None; needs 3.5                                                  |
| OpenSSH client and server         | 1:9.6p1-3ubuntu13.20         | NTRU Prime hybrid only; ML-KEM needs 9.9                         |
| Python                            | 3.12.3, using OpenSSL 3.0.13 | None                                                             |
| curl                              | 8.5.0, using OpenSSL 3.0.13  | None: Cloudflare's trace page showed `kex=X25519`                |
| Firefox                           | 161.0                        | Offers `X25519MLKEM768` by default; not measured on this machine |
| Google Chrome                     | 158.0.8127.88                | Offers `X25519MLKEM768` by default; not measured on this machine |

Read the same details on another Ubuntu-based machine with:

```bash
grep -E "^(VERSION|UBUNTU_CODENAME)=" /etc/os-release
dpkg-query -W -f '${Package} ${Version}\n' openssl openssh-client
apt-cache policy openssl openssh-client
python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "^(tls|kex)="
```

For OpenSSL and OpenSSH, the apt candidate was the installed version. Ubuntu
backports security fixes to an LTS release, not new algorithms, so a routine
`apt upgrade` will not bring ML-KEM to this release. Two consequences:

- Anything that uses the system OpenSSL stays classical for TLS, as `curl` and
  Python show.
- The workstation's own SSH server is the same OpenSSH 9.6p1. Probed from the
  Mac, it offered `sntrup761x25519-sha512@openssh.com` first and no ML-KEM. The
  Mac negotiated that NTRU Prime hybrid with it, with or without the
  `~/.ssh/config` override: the `^mlkem768x25519-sha256` preference falls
  through to the next hybrid both sides share.

The way forward is the next Linux Mint major release, built on a newer Ubuntu
LTS. Until then, the browsers, which bring their own TLS libraries, are the
post-quantum TLS clients on this machine.

### If The Web Server Is Not Post-Quantum

1. Update the firmware or OS of the device that terminates TLS. A release built
   on OpenSSL 3.5 or later usually offers the hybrid by default, as pfSense and
   Proxmox show.
1. On a server you configure yourself, check for a hard-coded list of curves or
   groups. Such a list can leave out `X25519MLKEM768` even on a new library.
1. Move the endpoint to TLS 1.3. Hybrid groups exist only in TLS 1.3.
1. For an appliance with no update, put a reverse proxy with a current TLS
   library in front of it.
1. Re-run the check after every update.

## SSH

OpenSSH has offered a hybrid key exchange for years. Version 9.0 made the NTRU
Prime hybrid `sntrup761x25519-sha512@openssh.com` the default; 9.9 added
`mlkem768x25519-sha256` and the standard name `sntrup761x25519-sha512`. Version 10.0 made
`mlkem768x25519-sha256` the default. Version 10.1 warns when a connection uses a
classical key exchange.

Check what a live connection negotiates. The command stops before
authentication, so it needs no credentials:

```bash
ssh -vv -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityFile=/dev/null \
  -o PreferredAuthentications=none {user}@{host} true 2>&1 \
  | grep -E "kex: algorithm:|kex: server->client cipher"
```

On 7 December 2026, from a MacBook with OpenSSH 10.5p1, this was the surprise of
the day:

| Host                    | OpenSSH defaults (`-F /dev/null`) | macOS system configuration |
| ----------------------- | --------------------------------- | -------------------------- |
| `github.com`            | `mlkem768x25519-sha256`           | `ecdh-sha2-nistp256`       |
| Proxmox, OpenSSH 10.0p2 | `mlkem768x25519-sha256`           | `ecdh-sha2-nistp256`       |
| TrueNAS, OpenSSH 9.2p1  | `sntrup761x25519-sha512`          | `ecdh-sha2-nistp256`       |

Every server offered a hybrid exchange, and the Mac still negotiated a classical
one. The culprit is the macOS system profile `/etc/ssh/crypto/apple.conf`. It
sets `KexAlgorithms ^ecdh-sha2-nistp256`, which puts a classical exchange first
in the client's list. The server picks the first algorithm on that list it also
supports.

The fix is a `Host *` block at the end of `~/.ssh/config`. OpenSSH reads the
user file before the system files and keeps the first value it sees:

```text
Host *
  KexAlgorithms ^mlkem768x25519-sha256
  Ciphers ^aes256-gcm@openssh.com
```

The `^` moves the algorithm to the front and keeps the rest of the list, so
older servers still connect. After the change, all three hosts negotiated a
hybrid exchange, and the cipher moved from AES-128 to AES-256. The `Ciphers`
line is optional: AES-128 is fine against a quantum attacker, and I prefer
AES-256 for a larger margin. TrueNAS still
uses the NTRU Prime hybrid, because its OpenSSH 9.2 has no ML-KEM. That is
still a hybrid post-quantum exchange.

Two more commands explain a classical result:

```bash
ssh -G {host} | grep -i "^kexalgorithms"
ssh -Q kex | grep -i -E "mlkem|sntrup"
```

The first shows the client's effective order, with every configuration file
applied. The second shows whether the installed OpenSSH supports a hybrid at
all.

### Every SSH Server On The LAN

The server's own list shows what it can do, whatever the client prefers. The
`-vv` output prints it after `peer server KEXINIT proposal`:

```bash
ssh -vv -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes \
  -o IdentityFile=/dev/null -o PreferredAuthentications=none {user}@{host} true 2>&1 \
  | grep -A1 "peer server KEXINIT proposal" | grep "KEX algorithms"
```

On 8 December 2026, from the Linux Mint workstation:

| Device                                      | SSH server                   | Hybrids offered, first one first                  |
| ------------------------------------------- | ---------------------------- | ------------------------------------------------- |
| pfSense gateway                             | OpenSSH 10.3                 | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` |
| Proxmox VE                                  | OpenSSH 10.0p2 (Debian 13)   | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` |
| XigmaNAS                                    | OpenSSH 10.2 (FreeBSD)       | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` |
| Home Assistant                              | OpenSSH 10.3                 | `mlkem768x25519-sha256`, `sntrup761x25519-sha512` |
| UniFi access point and both switches        | Dropbear 2025.89             | `sntrup761x25519-sha512`, `mlkem768x25519-sha256` |
| TrueNAS                                     | OpenSSH 9.2p1 (Debian 12)    | `sntrup761x25519-sha512` only                     |
| Linux Mint workstation, probed from the Mac | OpenSSH 9.6p1 (Ubuntu 24.04) | `sntrup761x25519-sha512@openssh.com` only         |

Every SSH server on the LAN offers a hybrid. That is a much better picture than
the web admin pages, where only two of five do. Even the small Dropbear server
on the UniFi gear offers both hybrids.

### Testing SSH From The Linux Mint Workstation

The workstation's own client is the weak end. I checked it in four steps.

First, the version and the hybrids it supports:

```bash
ssh -V
ssh -Q kex | grep -i -E "mlkem|sntrup"
```

Linux Mint 22.3 ships `OpenSSH_9.6p1 Ubuntu-3ubuntu13.20`. Its only hybrid is
`sntrup761x25519-sha512@openssh.com`. It has no ML-KEM, which needs OpenSSH 9.9
or later.

Second, whether any configuration file changes the defaults, as `apple.conf`
does on the Mac:

```bash
ssh -G {host} | grep -i -E "^(kexalgorithms|ciphers) "
ssh -F /dev/null -G {host} | grep -i -E "^(kexalgorithms|ciphers) "
grep -rn -i -E "^\s*(kexalgorithms|ciphers)" ~/.ssh/config /etc/ssh/ssh_config /etc/ssh/ssh_config.d/
```

The two `ssh -G` lists were identical, with
`sntrup761x25519-sha512@openssh.com` first in `kexalgorithms`. There was no
`~/.ssh/config`, and no system file set `KexAlgorithms` or `Ciphers`. Unlike the
Mac, Linux Mint leaves the OpenSSH defaults alone.

Third, what each connection negotiates with the full configuration, using the
live-connection check from above. All eight devices negotiated
`sntrup761x25519-sha512@openssh.com` with the `chacha20-poly1305@openssh.com`
cipher. ChaCha20 uses a 256-bit key, so the cipher needs no change either.

Fourth, whether an update brings ML-KEM:

```bash
apt-cache policy openssh-client
```

The installed `1:9.6p1-3ubuntu13.20` was also the candidate, so no package
update is available on this release.

So the workstation needed no SSH fix. Its client already puts its best hybrid
first, and every server accepts it. That is still a hybrid post-quantum
exchange, built on NTRU Prime rather than the NIST-standardized ML-KEM. Moving
to ML-KEM waits for a Linux Mint release with OpenSSH 9.9 or later.

## Wi-Fi

Home Wi-Fi is not post-quantum, and no consumer setting makes it so. Read the
security mode:

```bash
# macOS
system_profiler SPAirPortDataType | grep -A 12 "Current Network Information:" | grep "Security:"
# Linux with NetworkManager
nmcli -f IN-USE,SSID,SECURITY device wifi list | grep '^\*'
```

| Mode                 | Key setup                                | Quantum exposure                                                               |
| -------------------- | ---------------------------------------- | ------------------------------------------------------------------------------ |
| WPA2-Personal        | Pre-shared passphrase                    | Anyone who knows or guesses the passphrase can decrypt recorded traffic today. |
| WPA3-Personal        | SAE, an elliptic-curve password exchange | Shor's algorithm opens recorded handshakes to offline password guessing.       |
| WPA2/WPA3 transition | Either                                   | Only as strong as WPA2-Personal.                                               |

My network reported `WPA3 Personal`. Under a quantum attacker, the strength of
the Wi-Fi password decides the exposure. So:

1. Use a long, random Wi-Fi password.
1. Turn off WPA2/WPA3 transition mode once every device supports WPA3.
1. Treat Wi-Fi as one hop. Traffic inside a hybrid TLS or SSH session stays
   protected even when the Wi-Fi layer falls.

## VPN

A VPN is post-quantum only when its key exchange adds ML-KEM, or mixes a secret
pre-shared key into the session keys.

For WireGuard, add a per-peer `PresharedKey`. It is mixed into the handshake, so
a quantum attacker who breaks Curve25519 still lacks the session keys.

```bash
wg genpsk                 # generate one key per peer pair
sudo wg show              # peers with a key show "preshared key: (hidden)"
```

Put the same `PresharedKey` line in the `[Peer]` section on both ends.
Distribute it out of band, and keep it as secret as a private key.

For OpenVPN, the TLS control channel follows the TLS library. OpenVPN 2.7 logs
`key agreement: X25519MLKEM768` on the `Control Channel:` line when the hybrid is
in use. Where no hybrid group is available, `tls-crypt-v2` wraps each client's
handshake in its own secret symmetric key, which protects against recording.
That is a stopgap: plain `tls-crypt` shares one key across all clients, and
neither gives forward secrecy.

A corporate VPN client on the same laptop is out of scope. It is the employer's
to fix. A TLS check against its gateway shows only what the gateway accepts, not
what the client negotiates.

## Email

Email crosses several hops, and each hop has its own key exchange. A message is
protected only where every hop is post-quantum, or where the message itself is
encrypted with a post-quantum algorithm. S/MIME and PGP in everyday mail clients
are classical today. GnuPG 2.5 and later can create a hybrid ML-KEM key, but every
recipient needs one too.

Check the mail provider's endpoints with the same `openssl s_client` command.
For the receiving mail server, find it with `dig +short MX {domain}` and add
`-starttls smtp` on port 25. Many home networks block outbound port 25.

On 7 December 2026, Gmail's MX host accepted `X25519MLKEM768`. The Microsoft
365 endpoints I tried chose P-384 and refused both `X25519MLKEM768` and
`SecP384r1MLKEM1024`. Do not email
anything that must stay secret for years.

## Summary

| Area                    | Status on my LAN                                                       | Fix                                                                                |
| ----------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Web browsers            | Hybrid in Chrome, Firefox, and Safari                                  | Keep them updated.                                                                 |
| Public websites         | Hybrid on most; `github.com` classical                                 | Nothing to do on the client side.                                                  |
| Admin pages             | Hybrid on pfSense and Proxmox; classical on UniFi, XigmaNAS, TrueNAS   | Update firmware; front old appliances with a reverse proxy.                        |
| Home Assistant UI       | Plain HTTP                                                             | Add TLS.                                                                           |
| Workstation TLS library | OpenSSL 3.0, classical                                                 | Move to the next Linux Mint major release; use the browsers until then.            |
| SSH servers             | All offer a hybrid                                                     | Update TrueNAS and the Linux Mint workstation for ML-KEM.                          |
| SSH clients             | Hybrid after the macOS `~/.ssh/config` fix; NTRU Prime from Linux Mint | Override the macOS profile; ML-KEM on Linux Mint waits for the next major release. |
| Wi-Fi                   | Classical (WPA3-Personal)                                              | Long random password; WPA3 only.                                                   |
| WireGuard               | Classical without a pre-shared key                                     | Add `PresharedKey` to each peer.                                                   |
| Email                   | Depends on the provider                                                | Keep long-lived secrets out of email.                                              |

Re-run the checks after every firmware or OS update. Results change as vendors
ship new TLS and SSH libraries.

## References

- [NSA Cybersecurity Advisory: Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF),
  December 2026
- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography),
  2 December 2026
- [Q-Day Is Coming for Your Encryption. Here's Your Post-Quantum Survival Guide](https://www.bitsight.com/blog/post-quantum-cryptography-migration-guide),
  Bitsight, 1 December 2026
- [OpenSSH release notes](https://www.openssh.com/releasenotes.html)
- [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/), hybrid ML-KEM groups
  for TLS 1.3
