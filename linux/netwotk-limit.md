# Network Limit Bandwidth via Wondershaper

Wondershaper is a small shell script that wraps `iproute2`'s `tc`. It attaches an HTB qdisc to one
network interface and caps that interface's download and upload rate, keeping interactive traffic
(SSH, ping, ACKs) ahead of bulk traffic. One command, one interface, no per-flow rules.

References:

- <https://github.com/magnific0/wondershaper> — upstream, version 1.4.1
- <https://manpages.debian.org/bookworm/wondershaper/wondershaper.8.en.html> — Debian package, version 1.1a

## Table of Contents

- [Install](#install)
- [Check Which Syntax You Have](#check-which-syntax-you-have)
- [Find the Interface to Shape](#find-the-interface-to-shape)
- [Pick the Rate Values](#pick-the-rate-values)
- [Apply the Limit](#apply-the-limit)
- [Check and Clear the Limits](#check-and-clear-the-limits)
- [Persist Across Reboot](#persist-across-reboot)
- [Verify With Real Traffic](#verify-with-real-traffic)
- [What It Does Under the Hood](#what-it-does-under-the-hood)
- [Shape One VM or Container Instead of the Whole NIC](#shape-one-vm-or-container-instead-of-the-whole-nic)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Quick Reference](#quick-reference)

---

## Install

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install -y wondershaper
```

Fedora:

```bash
sudo dnf install -y wondershaper
```

RHEL / AlmaLinux / Rocky (EPEL):

```bash
sudo dnf install -y epel-release
sudo dnf install -y wondershaper
```

Latest upstream version (installs to `/usr/bin/wondershaper` and ships a systemd unit and
`/etc/systemd/wondershaper.conf`):

```bash
git clone https://github.com/magnific0/wondershaper.git
cd wondershaper
sudo make install
```

> `wondershaper` only needs `tc` (package `iproute2`, installed by default) and root rights. It is a
> wrapper, not a daemon — nothing keeps running afterwards, the rules live in the kernel.

---

## Check Which Syntax You Have

Two incompatible CLIs are in the wild. Confirm yours before copy-pasting anything below:

```bash
man wondershaper | head -20    # or: sudo wondershaper -h
dpkg -s wondershaper | grep Version   # Debian/Ubuntu
```

| Version | Syntax | Example |
| ------- | ------ | ------- |
| 1.1a (Debian/Ubuntu apt, EPEL) | positional | `wondershaper eth0 10240 5120` |
| 1.4.x (upstream `make install`) | flags | `wondershaper -a eth0 -d 10240 -u 5120` |

Both take rates in **kilobits per second (Kbps)**, never in KB/s or MB/s.

---

## Find the Interface to Shape

```bash
ip -br addr            # short list: name, state, address
ip route get 8.8.8.8   # which interface actually carries your traffic
```

> Shaping the wrong device is the number-one reason "it had no effect". On a Proxmox or KVM host the
> traffic of the guests leaves through the bridge (`vmbr0`, `br0`), not through the physical NIC. On a
> Docker host, container traffic goes through `docker0` and the `veth*` pair, not through `eth0`.

---

## Pick the Rate Values

Shape to roughly **90–95% of the real link capacity**. If you set the limit at or above the true
capacity, the queue forms somewhere outside your control (modem, ISP, switch) and latency suffers —
which is exactly the problem wondershaper exists to remove.

| Rate (Kbps) | Approx. throughput | Typical use |
| ----------- | ------------------ | ----------- |
| `1024`      | 0.13 MB/s          | throttled background sync |
| `8192`      | 1 MB/s             | capped test / demo machine |
| `51200`     | 6.4 MB/s           | backup NIC cap |
| `102400`    | 12.8 MB/s          | 100 Mbit link at ~100% |
| `94000`     | 11.8 MB/s          | 100 Mbit link at ~95% |
| `950000`    | 118.8 MB/s         | 1 Gbit link at ~95% |

Convert: `Kbps = MB/s x 8000`. Measure the honest link speed first from the same machine:

```bash
sudo apt install -y iperf3 speedtest-cli
iperf3 -c <server>            # what this host really gets
speedtest-cli --simple
```

---

## Apply the Limit

### Debian / Ubuntu apt package (1.1a, positional)

```bash
# sudo wondershaper <interface> <download-kbps> <upload-kbps>
sudo wondershaper eth0 10240 5120
```

### Upstream 1.4.x (flags)

```bash
# sudo wondershaper -a <interface> -d <download-kbps> -u <upload-kbps>
sudo wondershaper -a eth0 -d 10240 -u 5120
```

| Option | Meaning |
| ------ | ------- |
| `-a <adapter>` | Interface to shape |
| `-d <rate>` | Download (ingress) cap in Kbps |
| `-u <rate>` | Upload (egress) cap in Kbps |
| `-c` | Clear the limits from the adapter |
| `-s` | Show the adapter's current shaping state |
| `-p` / `-f <file>` | Load rates from a preset file instead of the command line |

You can cap only one direction — omit the other flag:

```bash
sudo wondershaper -a eth0 -u 5120     # upload only
```

> Rate limiting is per interface, per direction. If a host has several NICs carrying traffic, each
> interface needs its own `wondershaper` call.

---

## Check and Clear the Limits

```bash
# wondershaper state (1.1a)
sudo wondershaper eth0
sudo wondershaper clear eth0

# wondershaper state (1.4.x)
sudo wondershaper -s -a eth0
sudo wondershaper -c -a eth0

# read the kernel directly — always works, any version
tc -s qdisc show dev eth0
tc -s class show dev eth0
tc -s qdisc show dev ifb0      # the device download limiting is applied to
```

`tc` output with no qdisc reads `qdisc noqueue 0:`. Once shaped you should see
`qdisc htb 1:` on the interface and a second `htb` on `ifb0`.

---

## Persist Across Reboot

Kernel qdiscs are wiped by a reboot and by any `ip link set <iface> down/up`, so add a unit.

### 1. Environment file

```bash
sudo nano /etc/wondershaper.conf
```

```bash
IFACE="eth0"
DSPEED="10240"
USPEED="5120"
```

### 2. Unit

```bash
sudo nano /etc/systemd/system/wondershaper.service
```

```ini
[Unit]
Description=Bandwidth shaper / network rate limiter
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
EnvironmentFile=/etc/wondershaper.conf
# Debian/Ubuntu apt package (positional):
ExecStart=/usr/sbin/wondershaper $IFACE $DSPEED $USPEED
ExecStop=/usr/sbin/wondershaper clear $IFACE
# Upstream 1.4.x instead:
# ExecStart=/usr/bin/wondershaper -a $IFACE -d $DSPEED -u $USPEED
# ExecStop=/usr/bin/wondershaper -c -a $IFACE

[Install]
WantedBy=multi-user.target
```

### 3. Enable it

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wondershaper.service
systemctl status wondershaper.service
```

Stop and remove the limits cleanly with:

```bash
sudo systemctl disable --now wondershaper.service
```

> The upstream git install already ships `wondershaper.service` plus
> `/etc/systemd/wondershaper.conf` (`IFACE`, `DSPEED`, `USPEED`) and runs `wondershaper -p`. In that
> case edit the shipped file and skip steps 1–2. Keep `KEY=VALUE` lines uncommented — systemd's
> `EnvironmentFile` ignores the ini-style `[wondershaper]` header the upstream file carries.

If download limiting is used, also make sure the `ifb` module loads at boot:

```bash
echo ifb | sudo tee /etc/modules-load.d/ifb.conf
```

---

## Verify With Real Traffic

Run traffic against a peer while the shape is active, and watch both ends.

```bash
# peer
iperf3 -s

# shaped host, upload test
iperf3 -c <peer>

# shaped host, download test
iperf3 -c <peer> -R

# live view while it runs
sudo apt install -y iftop nload
sudo iftop -i eth0 -P
sar -n DEV 1
```

Match the plateau to the cap: `-u 5120` should hold `iperf3` at about **5.12 Mbit/s (~0.64 MB/s)**.
A plateau well above the cap means the interface you shaped is not the one carrying the traffic.

---

## What It Does Under the Hood

`wondershaper` (1.4.1) issues plain `tc` commands. Egress:

```bash
tc qdisc add dev eth0 root handle 1: htb default 20
tc class add dev eth0 parent 1: classid 1:1 htb rate 5120kbit prio 5
tc class add dev eth0 parent 1:1 classid 1:10 htb rate 1024kbit ceil 4864kbit prio 1   # interactive
tc class add dev eth0 parent 1:1 classid 1:20 htb rate 2048kbit ceil 4864kbit prio 2   # bulk, default
tc class add dev eth0 parent 1:1 classid 1:30 htb rate 1024kbit ceil 4608kbit prio 3   # traffic we hate
tc qdisc add dev eth0 parent 1:10 handle 10: sfq perturb 10 quantum 6000
```

Ingress is mirrored to a virtual `ifb` (Intermediate Functional Block) device and shaped there,
because Linux cannot shape ingress directly:

```bash
modprobe ifb numifbs=1
ip link set dev ifb0 up
tc qdisc add dev eth0 handle ffff: ingress
tc filter add dev eth0 parent ffff: protocol ip u32 match u32 0 0 action mirred egress redirect dev ifb0
tc qdisc add dev ifb0 root handle 2: htb
tc class add dev ifb0 parent 2: classid 2:1 htb rate 10240kbit
```

Consequences worth knowing:

- Low-latency traffic (TOS `0x10`, ICMP, small TCP/ACK packets) gets class `1:10` and jumps the queue.
- Everything else lands in the default class `1:20`.
- The caps are a **ceiling**, not a reservation. Idle bandwidth is not held for you.

---

## Shape One VM or Container Instead of the Whole NIC

Wondershaper has no per-process or per-VM notion — it shapes a whole interface. To throttle a single
guest or container, apply `tc` to that guest's own tap/veth, which is exactly the interface whose
traffic you want capped.

Proxmox: VM 101's tap on `vmbr0`, capped at 50 Mbit/s.

```bash
tc qdisc add dev tap101i0 root handle 1: htb default 10
tc class add dev tap101i0 parent 1: classid 1:10 htb rate 50mbit ceil 50mbit
tc filter add dev tap101i0 parent 1: protocol ip prio 1 u32 match u32 0 0 flowid 1:10
tc -s class show dev tap101i0
tc qdisc del dev tap101i0 root      # remove
```

Docker / Kubernetes: cap one container's egress by shaping its `veth` (find it with
`docker inspect -f '{{.NetworkSettings.SandboxKey}}' <container>` then `ip -o link | grep <id>`), or
use the CNI `kubernetes.io/egress-bandwidth` / `kubernetes.io/ingress-bandwidth` pod annotations,
which need a CNI with the bandwidth plugin enabled.

Related notes: [netplan.md](./netplan.md), [proxmox-cloudinit-vm.md](./proxmox-cloudinit-vm.md),
[kube-tips.md](../kubernetes/kube-tips.md).

---

## Limitations

| Limit | Detail |
| ----- | ------ |
| Whole interface only | Every process, container and VM behind that NIC shares the cap. Use `tc` on the veth/tap instead. |
| Local only | It shapes this host. It cannot shape a router, a switch port, or another machine. |
| Lost on reboot | And on `ip link set down/up`, a VLAN/bridge rebuild, or a systemd-networkd reload. |
| IPv4 filters | The `u32` filters the script installs are IPv4; IPv6 traffic is not prioritised the same way. |
| Not a firewall | No per-host or per-port selection without hand-written `tc filter` rules. |
| Heavy offload NICs | Hardware offloads (GRO/TSO) can make measured shaping drift at multi-gigabit rates. |
| Conflicts with other `tc` users | The script replaces the root qdisc. The Kubernetes bandwidth plugin, Flowlive, or another script on the same device will fight it. |

---

## Troubleshooting

| Symptom | Cause and fix |
| ------- | ------------- |
| `RTNETLINK answers: Operation not permitted` | Not root. Prefix `sudo` (needs `CAP_NET_ADMIN`). |
| `RTNETLINK answers: File exists` | A qdisc is already attached. Run `wondershaper clear <iface>` first, then re-apply. |
| `modprobe: FATAL: Module ifb not found` | Download limiting needs `ifb`. Install the kernel's extra modules (`linux-modules-extra-$(uname -r)`) and `sudo modprobe ifb numifbs=1`. |
| Upload capped, download is not | Same as above, or `ifb0` is down: `ip link set dev ifb0 up`. |
| Nothing changes at all | Wrong interface. Check `ip route get <target>`. On hosts, shape the bridge (`vmbr0`, `br0`, `docker0`) or the veth. |
| Limit gone after reboot | Expected. Install the unit from [Persist Across Reboot](#persist-across-reboot). |
| Kernel has no HTB | `sudo modprobe sch_htb`, then check `tc qdisc show dev <iface>` is no longer `noqueue`. |
| Need per-process limits instead | Use `trickle -d 500 -u 200 <cmd>` (userspace proxy, per command) or `cgroup v2` + `net_cls` + `tc`. |

---

## Quick Reference

```bash
sudo apt install -y wondershaper              # install (Ubuntu/Debian)
ip -br addr                                    # name of the interface
ip route get 8.8.8.8                           # confirm which one carries traffic

sudo wondershaper eth0 10240 5120              # apt 1.1a: <iface> <down> <up> in Kbps
sudo wondershaper -a eth0 -d 10240 -u 5120     # upstream 1.4.x: same limits

sudo wondershaper eth0                         # show state (1.1a)
sudo wondershaper -s -a eth0                   # show state (1.4.x)
tc -s class show dev eth0                      # kernel truth

sudo wondershaper clear eth0                   # remove limits (1.1a)
sudo wondershaper -c -a eth0                   # remove limits (1.4.x)

sudo systemctl enable --now wondershaper.service   # survive a reboot
iperf3 -c <peer> ; iperf3 -c <peer> -R         # measure up and down
```
