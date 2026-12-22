# Swapped-path capture — sniffer ota-nuc1, UE ota-nuc2

2026-12-19 after swapping roles. Cell n78 20 MHz TDD ARFCN 629334. gNB still `pc11-fort` / `ota-x310-1` (TX 31.5 / RX 37.5). Sniffer `rx_gain` 70. UE IMSI `999990000000001`, PDU **10.45.1.6**, RSRP about −82 dBm.

## Sniffer

| File | Notes |
|---|---|
| `sniffer.log` | 5 min UDP attempt: SIB1 ~14:04, ~3924 DL-SCH, 0 UL-SCH, RRC Setup |
| `sniffer.pcap` | MAC pcap for that session (480 KB) |
| `sniffer-1m.log` | sniffer during the 1 Mbps UDP hold |
| `sniffer-1m.pcap` | MAC pcap for the 1 Mbps hold (376 KB) |
| `sniffer-full.log` | docker logs with USB/ASN.1 noise stripped |

Opposite-side sniffer: lots of DL-SCH, little/no UL-SCH. That is expected.

## User plane (bind 10.45.1.6)

| File | Result |
|---|---|
| `iperf-dl-1m.log` | UDP DL 1 Mbps × 120 s, 0% loss |
| `iperf-ul-1m.log` | UDP UL 1 Mbps × 60 s, 0% loss |
| `ping.log` | ping hold during that run |
| `iperf-dl-5min.log` | 5 min attempt did not complete (PDU dropped ~67–115 s) |

## Core / UE / gNB

- `ue.log` — attach on ota-nuc2
- `open5gs.log` — IMSI …0001 Registration / srsapn / N2
- `gnb.log` — `/tmp/gnb.log` from `srsran_gnb` (small; RRC info)
