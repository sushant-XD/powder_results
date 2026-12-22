# Indoor OTA: X310 gNB + COTS UE + sni5gect

n78 20 MHz TDD **3430–3450 MHz**, ARFCN **629334**, SSB **628992**, 30 kHz, PCI 1, PLMN **00101**, TAC 7. Autostart off.

## Topology (this experiment)

| Role | Client id | Node | SSH |
|---|---|---|---|
| gNB + Open5GS | `gnb` | `pc11-fort` (d740) | `ssh jjm702@pc11-fort.emulab.net` |
| X310 | `gnb-sdr` | `ota-x310-1` | no SSH; 192.168.40.2 |
| Sniffer (B210) | `sniffer` | `ota-nuc2` | `ssh jjm702@ota-nuc2.emulab.net` |
| Quectel RM500Q-GL | `ue` | `ota-nuc1` | `ssh jjm702@ota-nuc1.emulab.net` |

Cell yaml: `configs/gnb.yaml`. Sniffer: `configs/sniffer.yaml`. SIM: IMSI `999990000000000`, APN `srsapn`, UE IP **10.45.1.4**, UPF **10.45.1.1**.

**Do not** `boot.sh ue rtue` (srsUE 23.04 is FDD 15 kHz; will not camp n78).

## What broke (and the fix)

| Symptom | Cause | Fix |
|---|---|---|
| GHCR `srsgnb` unusable on d740 | needs x86-64-v4 | first `boot.sh gnb` **builds** `powder-srsgnb:x86-64-v4` (long). Reuse image after that. |
| `RFNoC protocol mismatch` | FPGA ≠ UHD 4.7 in the gNB image | `uhd_image_loader` **from the gNB container** (`fpga=XG`), then List View **Power Cycle `gnb-sdr` only** (not `pc11-fort`). Ping ≠ FPGA match. |
| `Rx gain 40 dB is out-of-range` | X310 UBX RX max **37.5** | live `rx_gain: 37.5` (tx stays 31.5). Repo `configs/gnb.yaml` may still say 40. |
| gNB stdout has no UE | `all_level: error`, `rrc_level: none` | look at **Open5GS** `Registration complete` / IMSI. |
| `Network is unreachable` / QMI `OutOfCall` | PDU idle-released (~30s); or `wwan0` down; leftover `--client-no-release-cid` | `ping -I wwan0 10.45.1.1`. Bare ping uses campus `eno1`. Re-QMI or CFUN 0/1. Do not default-route via **10.45.1.5**. |
| Sniffer only SIB1 / RA-RNTI 253,267 | those workers are from SIB1, **not** a UE; must lock **before** RACH; `rx_gain` 40 missed PRACH | sniffer `rx_gain: **70**`, restart sniffer, wait SIB1, **then** `AT+CFUN=0` / `1`. `boot.sh ue` while already `C5GREG 5` does **not** RACH. |
| `LIBUSB_ERROR_CODE -10` on B210 | USB noise | can still decode; ignore if SIB1/C-RNTI appear. |
| `prach-RootSequenceIndex` l839 vs l139 | ASN.1 | ignore. |

Success: sniffer `tc-rnti` (e.g. 17924), RRC Setup, Registration accept. UE RSRP ~-94 dBm.

## Commands (full bring-up)

SSH as `jjm702`. Wait List View **Startup Finished**.

### 1. gNB (`pc11-fort`) — first experiment only, long compile

```bash
ssh jjm702@pc11-fort.emulab.net
sudo COMPOSE_BAKE=false /local/repository/boot.sh gnb
```

After images exist, **do not rebuild**. If gNB is stopped: `sudo docker start open5gs_5gc srsran_gnb`.

If **RFNoC mismatch**:

```bash
sudo docker stop srsran_gnb
sudo docker run --rm --network host --privileged \
  -v /local/rtue/.uhd_images:/usr/local/share/uhd/images:ro \
  -e UHD_IMAGES_DIR=/usr/local/share/uhd/images \
  --entrypoint uhd_image_loader powder-srsgnb:x86-64-v4 \
  --args "type=x300,addr=192.168.40.2,fpga=XG"
```

List View → **`gnb-sdr` / `ota-x310-1`** → Power Cycle. Wait ready, ping `192.168.40.2`.

If **rx_gain out-of-range**: set `rx_gain: 37.5` in `/local/repository/configs/gnb.yaml`, then `sudo docker restart srsran_gnb`.

```bash
sudo docker logs -f --since 1m srsran_gnb   # want: Cell pci=1 … ==== gNB started ===
sudo docker logs -f open5gs_5gc             # want: Registration complete imsi-999990000000000
```

### 2. Sniffer (`ota-nuc2`) — before the UE RACHes

`configs/sniffer.yaml`: `rx_gain: 70`. First time: `sudo /local/repository/boot.sh sniffer`. Later:

```bash
sudo sed -i 's/rx_gain: 40/rx_gain: 70/' /local/rtue/powder/configs/sniffer.yaml
sudo docker restart sni5gect_b210
sudo docker logs -f sni5gect_b210
```

Wait for **SIB1 received successfully** (RA-RNTI 253/267 is not a UE).

### 3. UE (`ota-nuc1`) — only after SIB1

If not registered: `sudo /local/repository/boot.sh ue`.

If already `C5GREG 5` and you need a **new RACH** for the sniffer:

AT on `/dev/ttyUSB2` (sudo): `AT+CFUN=0`, wait ~8s, `AT+CFUN=1`, poll `AT+C5GREG?` until state 1 or 5.

```bash
sudo qmicli -d /dev/cdc-wdm0 --wds-start-network=apn=srsapn,ip-type=4 --client-no-release-cid
sudo ip addr replace 10.45.1.4/32 dev wwan0
sudo ip route replace 10.45.1.1/32 dev wwan0 src 10.45.1.4
ping -I wwan0 -c 3 10.45.1.1
```

Sniffer must then show **tc-rnti** / RRC Setup. Start iperf **immediately** (`-B 10.45.1.4`). PDU idle-releases in ~30s; sniffer `uetracker.close_timeout` is **5000 ms** — no MAC and it deactivates the UE.

### 4. iperf (air interface, not 8.8.8.8)

`pc11-fort`: `sudo docker exec -it open5gs_5gc iperf3 -s -B 10.45.1.1 -p 5201`

`ota-nuc1`: `iperf3 -c 10.45.1.1 -B 10.45.1.4 -p 5201 -t 120 -i 1`  
Downlink: add `-R`. UDP: `-u -b 8M`.

## Logs (this machine)

- Process copy: `INDOOR-OTA-X310.md`, `runs/2026-12-19-ota/INDOOR-OTA-X310.md`
- `runs/2026-12-19-ota/logs/srsran_gnb.clean.log` — cell start only (gNB stdout has no UE)
- `runs/2026-12-19-ota/logs/open5gs_ue.clean.log` — AMF/IMSI
- `runs/2026-12-19-ota/logs/cots-ue.log` — attach
- `runs/2026-12-19-ota/logs/sni5gect_17925.clean.log` — ordered capture: SIB1 then **tc-rnti 17925**, RRC, DL-SCH, UL-SCH; core then sent **PDU session release** (~30s). Tracker not dropped (`close_timeout` 300000).
- `runs/2026-12-19-ota/logs/UE-17925.pcap` — MAC pcap for 17925
- TCP iperf transferred **0 bytes**; ICMP worked until SMF/N2 released the PDU. That is why there is not 5 minutes of user-plane.
