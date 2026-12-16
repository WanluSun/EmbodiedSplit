# Private 5G transport for a Jetson edge testbed

The testbed connects four Jetson AGX Xavier nodes to a Jetson AGX Thor over one standalone 5G cell. A workload on a Xavier sends ordinary IPv4 traffic to `10.45.0.1` on Thor. The experimenter chooses the application protocol and port. Linux selects the radio path through the Xavier's modem interface. Wi-Fi remains available for SSH throughout an experiment.

## Follow a packet from Xavier to Thor

```mermaid
flowchart LR
    subgraph UE["Jetson AGX Xavier"]
        app["Application"] -->|"usb1 · CDC-NCM"| modem["RM500U"]
    end
    modem -->|"NR n78"| radio["USRP B210"]
    subgraph host["Jetson AGX Thor"]
        gnb["srsRAN gNB"] -->|"N3 · GTP-U"| upf["Open5GS UPF"]
        upf -->|"ogstun"| rx["Application · 10.45.0.1"]
        gnb ---|"N2 · SCTP"| amf["Open5GS AMF"]
    end
    radio -->|"USB 3"| gnb
```

Each Xavier has a Quectel RM500U-CNV and a test USIM. Linux presents the modem's USB data interface as an Ethernet device using the `cdc_ncm` driver. At the other end, Thor runs the srsRAN gNB and the Open5GS core. The gNB exchanges signalling with the Access and Mobility Management Function (AMF) over N2. It forwards user packets over N3 to the User Plane Function (UPF), which delivers the inner IP packet to Linux through `ogstun`. A receiver bound to `10.45.0.1` can therefore consume the workload's original payload directly on Thor.

A management login, a registered modem and a received application datagram establish three different facts. In this setup they can be checked independently, which matters when a model job remains reachable over SSH after its radio link drops.

## Reference configuration

The Thor deployment used Ubuntu 24.04 on ARM64, Open5GS 2.8.0, srsRAN Project 24.10.1 and UHD 4.6.0. The Xavier hosts used Ubuntu 20.04 with the Tegra 5.10 kernel. For a fresh installation, start with the upstream core and gNB guides, then apply the testbed settings below. [Open5GS quickstart](https://open5gs.org/open5gs/docs/guide/01-quickstart/) · [srsRAN gNB with commercial UEs](https://docs.srsran.com/projects/project/en/latest/tutorials/source/cotsUE/source/index.html)

- **Radio.** Connect the B210 to Thor over USB 3. The reference cell uses n78 TDD, 20 MHz channel bandwidth, 30 kHz subcarrier spacing and one transmit and one receive channel. The B210 runs at 23.04 MS/s with its internal clock. The configured downlink NR-ARFCN is `632628`. The synchronization signal block is at ARFCN `632256`, the value observed in the RM500U serving-cell report.
- **Network identity and session.** Set PLMN `00101` and tracking area code `7` on the gNB and AMF. Configure slice service type `1` in the network and subscriber profile. On the modem, select NR SA and n78, and configure context 1 for IPv4 with APN `internet`. The matching Open5GS subscriber session uses DNN `internet`.
- **Address assignment.** Provision each test USIM in the core with its own subscriber identity, matching authentication credentials and a distinct static UE address. The recorded mapping was Xavier1 `.10`, Xavier2-A `.11`, Xavier2-B `.12` and Xavier4 `.13`, all under `10.45.0.x`. Thor has `10.45.0.1/16` on `ogstun`. The Xavier startup service configures its modem interface with the assigned UE address and a `/24` prefix. When moving a SIM between hosts, update the host configuration to match the address assigned to that subscriber.

## Bring up the cell and a terminal

**On Thor**, check the core and the user-plane gateway. Once the B210 and the authorized RF path are ready, start the gNB. On the reference image the core starts at boot and the gNB is started explicitly. Its radio profile is installed at `/etc/whut5g/gnb.b210.n78.20mhz.yaml`.

```sh
systemctl is-active open5gs-amfd open5gs-smfd open5gs-upfd
ip -br -4 addr show dev ogstun
sudo systemctl start whut-srsran-gnb.service
ss -n -A sctp | grep 38412
```

Look for `10.45.0.1/16` on `ogstun` and an established SCTP association to the AMF on port `38412`. This confirms the gNB's control-plane connection. The next check exercises the user plane.

**On Xavier1**, identify the modem by its USB ID (`2c7c:0900`) and the `cdc_ncm` driver. The reference hosts expose the modem as `usb1` and also have a separate Jetson USB gadget interface. The testbed's `whut5g-rm500u.service` uses `INTERFACE=usb1` and `UE_ADDRESS=10.45.0.10` from `/etc/whut5g-rm500u.conf`. It starts the modem's data connection, configures the Linux address and retries a bound ping during startup. This is a one-shot unit. An `active (exited)` status records a successful startup check. To see whether the path is still usable, inspect the interface and send a fresh probe.

```sh
lsusb -t
ip -br link show dev usb1
ip -br -4 addr show dev usb1
ip route get 10.45.0.1 from 10.45.0.10
ping -n -I usb1 -c 4 10.45.0.1
```

For Xavier1, expect `LOWER_UP`, address `10.45.0.10/24`, a route containing `dev usb1`, and replies from Thor. To test the return path independently, run this on **Thor**. Substitute the subscriber's address when testing another node.

```sh
ping -n -I ogstun -c 4 10.45.0.10
```

## Carry an application datagram

The same socket interface works for an inference worker, a camera pipeline or a test process. Start the receiver on Thor first. This example receives one UDP datagram on port `8092`. A workload with an existing listener should use that listener's port.

**Thor**

```sh
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as receiver:
    receiver.bind(("10.45.0.1", 8092))
    payload, (source_ip, _) = receiver.recvfrom(2048)
    print(source_ip, payload.decode())
PY
```

**Xavier1**

```sh
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sender:
    sender.bind(("10.45.0.10", 0))
    sender.sendto(b"hello from Xavier1", ("10.45.0.1", 8092))
PY
```

Expected receiver output on **Thor**

```text
10.45.0.10 hello from Xavier1
```

Binding the sender selects the UE source address. The route lookup above verifies the outgoing interface. For a packet-level check, run the following command in a second terminal on **Thor** before sending. A capture on this interface shows the application datagram after GTP-U decapsulation.

```sh
sudo tcpdump -ni ogstun -c 1 'udp and dst host 10.45.0.1 and dst port 8092'
```

## Field diagnosis: registered modem, missing USB carrier

During a Xavier1 experiment, three other UEs remained reachable through the same cell. Xavier1's RM500U reported `NR5G-SA` on n78, an active IPv4 context and the expected `10.45.0.10` address. Meanwhile, Linux reported `NO-CARRIER` on `usb1`, with no IPv4 address on that interface. Those observations localized the immediate failure to the modem-to-host data path.

For this symptom, compare the following observations in order:

1. **Modem.** On an available AT port, `AT+C5GREG?` reports registration, `AT+CGACT?` reports whether context 1 is active, and `AT+CGPADDR=1` returns its assigned address. Each answers a different question.
2. **Host.** Read `/sys/class/net/usb1/carrier` and check the interface address. If carrier is zero despite an active modem session, check who owns the AT port with `sudo fuser -v /dev/ttyUSB2` on the reference image.
3. **Recovered path.** On Xavier1, two interactive serial sessions held the port, ModemManager was attempting a connection, and the direct-NCM startup unit was missing. We closed the serial sessions and installed and enabled the same unit used on the other Xaviers. Its startup script stops ModemManager before issuing AT commands. On an already configured node, `sudo systemctl restart whut5g-rm500u.service` reruns the sequence. Verify carrier, route and bound ping again.

The September 6, 2026 recovery check returned **300 of 300 ICMP replies** from Thor over 60 seconds at a 200 ms interval. Xavier1 measured a mean RTT of **31.9 ms** (range **13.0–53.1 ms**). All four UEs were reachable from Thor at the subsequent dashboard check. This observation covers the recovery interval. The available evidence does not identify what originally triggered the drop during the algorithm run.

## Read the dashboard during an experiment

Open `http://127.0.0.1:8088` on Thor. The **data-plane count** is the number of configured UE addresses that answer an ICMP probe sent through `ogstun` in the current sampling cycle. The service targets a 200 ms interval and gives each probe about 180 ms to complete. A missing sample can reflect delay or packet loss. The **management count** comes from separate probes to the Wi-Fi addresses.

The plotted value is end-to-end ICMP RTT between Thor and each Xavier. To measure inference latency, time the request and its application response. To measure UDP goodput, count payload bytes received over a stated interval and record the offered rate and loss alongside it. In the archived pair of 60-second UDP runs, both groups carried Xavier-to-Thor traffic, and the RTT samples were collected immediately before each load test. Those records support an uplink comparison under their recorded conditions.
