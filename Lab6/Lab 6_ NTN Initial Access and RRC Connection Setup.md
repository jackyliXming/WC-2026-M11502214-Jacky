---
title: 'Lab 6: NTN Initial Access and RRC Connection Setup'

---

# Lab 6: NTN Initial Access and RRC Connection Setup

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

Deviations from the handout commands

- **gNB:** PLMN, TAC and AMF IP were changed to match the local CN5G (`mcc 001`, `mnc 01`, `tracking_area_code 1`, `amf_ip_address 192.168.70.132`); NG Setup succeeded (gnb.log:60, 76).
- **UE:** OAI v2.4.0 does not accept the indexed `--rfsimulator.[0].*` syntax (`unknown option`), so `--rfsimulator.serveraddr`, `--rfsimulator.prop_delay` and `--rfsimulator.options` were used with the same values.
- **Runs:** In a first run, Random Access succeeded but only the last RLC segment of RRCSetupComplete reached the gNB (repeated RLC NACKs, uplink BLER up to 0.81), so the gNB never reported RRC_CONNECTED. The experiment was repeated; all evidence in this report comes from the second run, in which gnb.log:7976 shows `Received RRCSetupComplete (RRC_CONNECTED reached)`.

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

![Task1_uelog](Lab6_image/Task1_uelog.png)
> UE log lines 70–76 show that the UE loaded the SAT_LEO_TRANS channel model (600 km orbit) for both directions, and line 78 shows the configured propagation delay of 20 ms (153600 samples at 7.68 MS/s). Lines 86–196 report the delay and Doppler recomputed from the satellite–UE geometry: the first values are 18.885125 ms and +57.341459 kHz, and the delay keeps decreasing while the Doppler stays positive, meaning the satellite is approaching the UE. Line 99 (Initial sync successful, PCI: 0) shows that the UE still found and locked onto the cell under this delay and frequency offset.

Record the values from your log:

```text
Satellite orbit height        = 600 km            
Configured propagation delay  = 20 ms             
Observed downlink delay       = 18.885125 ms      
Observed DL Doppler shift     = 57.341459 kHz     
PCI                           = 0                 
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
> Ans : propagation delay (20 ms, line 78) is the fixed one-way delay configured on the RFsimulator with prop_delay 20. The Downlink delay (18.885125 ms, line 86) is the satellite-to-UE delay that the LEO channel model computes from the current satellite position and the UE position (position0 in ue.conf). Because the satellite is moving, the slant range changes continuously, so the computed delay differs from the fixed setting and keeps changing: it decreases from 18.885 to 18.747 ms within the first lines while the positive Doppler (+57.34 kHz) shows the satellite is approaching.
2. Which line proves that the UE successfully found and synchronized with the cell?
> Ans : Line 99: Initial sync successful, PCI: 0. It shows that the UE detected the PSS/SSS, decoded the PBCH, and achieved time and frequency synchronization with the cell (PCI 0) despite the ~18.9 ms delay and ~57 kHz Doppler shift, which was pre-compensated with --initial-fo 57340.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 15551
MIB transport channel = BCH
SIB1 frame number = 15552
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 1 (0x000001)
```

![Task2_MIB](Lab6_image/Task2_MIB.png)
> Frame 15551: The MIB is carried on BCH (PBCH) at SFN 90, slot 0. It indicates numerology 0 (scs15or60), and pdcch-ConfigSIB1 (controlResourceSetZero = 2, searchSpaceZero = 2) tells the UE where to monitor the PDCCH that schedules SIB1. cellBarred = notBarred allows access.

![Task2_SIB1](Lab6_image/Task2_SIB1.png)
> SIB1 (frame 15552) is carried on DL-SCH, addressed with SI-RNTI, at SFN 90, slot 2. It provides cell access information (trackingAreaCode = 1, cellIdentity 12345678) and the scheduling of further system information: SIB2 in the legacy si-SchedulingInfo (period rf16), and SIB19 in the Rel-17 extension si-SchedulingInfo-v1700 (schedulingInfoList2-r17, period rf16, window position 2). cellBarredNTN-r17 = notBarred indicates that the cell allows NTN access.

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
> Ans : They are broadcast system information, not messages addressed to one UE. The gNB sends them periodically (in our capture, a MIB/SIB1 pair appears about every 20–40 ms, matching ssb-PeriodicityServingCell = ms20) so that any UE can acquire them at any time, whether it powers on, returns to the cell after a failed access, or needs to check for updates. Our own UE re-acquired them many times, because it returned to cell search after repeated Random Access failures.
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?
> Ans : NTN does not change this dependency chain. The MIB tells the UE where to find SIB1 (CORESET#0 and SearchSpace#0). SIB1 gives the cell access information, the RACH configuration that Msg1 needs, and si-SchedulingInfo-v1700. Without SIB1, the UE could not locate SIB19 to obtain the NTN timing and ephemeris information, nor could it send a PRACH preamble.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number               = 14453
Transport channel                = DL-SCH(SI-RNTI, SFN 193, slot 0)
ntn-UlSyncValidityDuration-r17   = s5(5 seconds)
cellSpecificKoffset-r17          = 40
ta-Common-r17                    = 3481491
ta-CommonDrift-r17               = -228503
ephemerisInfo-r17 type           = positionVelocity
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```
![Task2_SIB19](Lab6_image/Task2_SIB19.png)

> Frame 14453 is the SIB19 broadcast closest before the successful Random Access (epoch SFN 193), carried on DL-SCH with SI-RNTI. ntn-Config-r17 contains ntn-UlSyncValidityDuration s5, cellSpecificKoffset 40, ta-Common 3481491 (≈14.18 ms), ta-CommonDrift −228503 (≈−45.70 µs/s), and the satellite ephemeris as positionVelocity.

![Task2_SIB19_uelog1](Lab6_image/Task2_SIB19_uelog1.png)

> The handout's commands: Found SIB19 first appears at line 111, but timing_advance_ntn: returns nothing, because OAI v2.4.0 prints the NTN compensation as k_offset = … computed timing_advance instead. The next screenshot therefore searches for k_offset in the SIB19 used by the successful chain.

![Task2_SIB19_uelog2](Lab6_image/Task2_SIB19_uelog2.png)

> Lines 3525–3528: the UE received the same SIB19 (Epoch frame 193) and applied it: k_offset = 40 ms (40 slots), total_ta_ms = 28.353 ms, total_ta_drift = −91.40 µs/s, computed timing_advance = 217721 samples.


Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
> Ans : SIB19 provides NTN-specific assistance information that MIB and SIB1 do not contain: the satellite ephemeris (position and velocity), the common timing advance and its drift (ta-Common, ta-CommonDrift, ta-CommonDriftVariant) with an epoch time, the cell-specific scheduling offset (cellSpecificKoffset), and how long the UE may rely on this information for uplink synchronization (ntn-UlSyncValidityDuration). MIB tells the UE where to find SIB1, and SIB1 tells it how to access the cell; SIB19 tells it how to compensate for the satellite link.
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
> Ans : The satellite link adds a round-trip delay of tens of ms that keeps changing as the satellite moves. A terrestrial UE can rely on the RAR's timing advance alone, but over a satellite link the delay is far larger than the RAR timing advance range, so the UE must pre-compensate before sending Msg1. With the ephemeris and its own position, the UE computes its service-link delay and Doppler; with ta-Common and the drift, it adds the common (feeder-link) part and keeps updating it over time. In our run, this produced a pre-compensated timing advance of 28.35 ms (217721 samples). Because these values become outdated, ntn-UlSyncValidityDuration (5 s) limits how long the UE may use them.
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?
> Ans : Yes. cellSpecificKoffset-r17 = 40 in SIB19 (frame 14453) matches k_offset = 40 ms (40 slots) in UE log line 3528 (1 slot = 1 ms with numerology 0), and the epoch SFN 193 matches Epoch frame 193. Wireshark alone proves only that the gNB broadcast the value, and the UE log alone does not show where the value came from; together, they prove that the UE received this specific SIB19 and actually applied it to its uplink timing. The same holds for the timing advance: the UE's total TA and drift (28.353 ms, −91.40 µs/s) are exactly twice the broadcast ta-Common and ta-CommonDrift (≈14.18 ms, ≈−45.70 µs/s).

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

![Task3_list](Lab6_image/Task3_list.png)
> Excerpt of grep -nE 'PRACH': every attempt consists of a MAC line (selected RACH occasion) and a PHY line (actual transmission with preambleIndex). The log contains hundreds of attempts with different random preambles, so the counts and the successful chain were extracted with awk in the next screenshot.

![Task3_uelog1](Lab6_image/Task3_uelog1.png)
> The UE transmitted PRACH 613 times before Random Access succeeded (line 3538). Each failed attempt was followed by a RAR whose RAPID did not match, so the UE retransmitted with a new random preamble; after reaching preambleTransMax it returned to cell search and resynchronized. The successful chain starts at line 3531: frame.slot 198.4, preambleIndex 4, sent after the UE resynchronized (line 3514) and read SIB19 (lines 3525–3528).

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 613
Successful-chain PRACH frame.slot      = 198.4
Successful-chain preambleIndex         = 4
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 14460
RAPID                     = 4
RACH Attempt Number       = 0
```
![Task3_PRACH](Lab6_image/Task3_PRACH.png)
> The gNB tracer event RACH Preamble chosen for UE 0 (RAPID=4, attempt=0) is followed directly by the RAR in frame 14461 with RAPID 4 and Temporary C-RNTI 13655, the RNTI used by Msg3, Msg4, and RRCSetupComplete. The tracer context (SFN 198, subframe 4) matches the UE's transmission at frame.slot 198.4 exactly, because with numerology 0 one subframe equals one slot. The "FDD" radio type comes from the reused MAC-LTE event format, not from the cell configuration.

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
> Ans : preambleIndex 4, sent at frame.slot 198.4 (ue.log:3531), matches the tracer event with RAPID 4 in frame 14460 and the RAR with RAPID 4 in frame 14461. This identifies which of the UE's many PRACH transmissions actually completed the access: the gNB detected preamble 4 with the correct index, answered with a RAR the UE accepted, and the same Temporary C-RNTI (13655) then appears in Msg3, Msg4, and RRCSetupComplete. The match must be made by RAPID and position in the chain, not by simply taking the first or last PRACH.
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?
> Ans : No. The UE log is the evidence that a preamble was transmitted; the tracer only shows what the gNB detected and how it interpreted it. In our run, the UE log records 613 transmissions, and the PCAP contains many other tracer events and RARs whose RAPIDs differ from the UE's preambleIndex by a small amount. This shows that the gNB often received the preamble but, because of the residual timing error over the satellite link, mapped it to a neighbouring cyclic shift and therefore to a different RAPID. A preamble that is not matched by a tracer RAPID may have been mis-detected, missed, or answered too late, but it was still sent. In addition, RACH Attempt Number = 0 describes only that one tracer event; it does not mean the UE sent only one preamble.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number  = 14461
RA-RNTI           = 59 (0x003b)
RAPID             = 4
Timing Advance    = 0
Temporary C-RNTI  = 0x3557 (13655)
```

![Task3_RAR](Lab6_image/Task3_RAR.png)
> Frame 14461 is Msg2, the Random Access Response, sent at SFN 199, slot 1 and addressed to RA-RNTI 59, which matches the Msg1 occasion (ue.log:3530: slot 4, symbol 2 → 1 + 2 + 14 × 4 = 59). Its MAC subPDU carries RAPID 4, matching the UE's preambleIndex and the tracer event in frame 14460. It assigns Temporary C-RNTI 0x3557 (13655), an uplink grant for Msg3 (MCS 1, TPC 0 dB), and a Timing Advance of 0, because the UE had already pre-compensated 28.35 ms using SIB19.

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
> Ans : Yes. The RAR's RAPID 4 matches preambleIndex 4 sent at frame.slot 198.4 (ue.log:3531) and the tracer event RAPID 4 in frame 14460. This means the gNB detected the UE's preamble with the correct index and this RAR is addressed to it, so the UE accepts the RAR, unlike the earlier attempts, where the RAPID differed from the preambleIndex and the UE logged doesn't match the intended RAPID. The RA-RNTI 59, computed from the same PRACH occasion, confirms the match.
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?
> Ans : The Temporary C-RNTI (13655) is the identity the gNB uses to address this UE before contention is resolved: the UE uses it to send Msg3 on the granted PUSCH, and the gNB uses it to send Msg4. If contention resolution succeeds, it becomes the UE's C-RNTI. The same RNTI should appear as the Context RNTI in Msg3 RRCSetupRequest (frame 14468), Msg4 RRCSetup (frame 14469), and RRCSetupComplete (frame 15553).

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 14468
Context RNTI                 = 0x3557 (13655)
ue-Identity type             = randomValue(a78e9a839e,39 bits)
establishmentCause           = mo-Signalling
```

![Task4_Msg3_RRCSetupRequest](Lab6_image/Task4_Msg3_RRCSetupRequest.png)
> Frame 14468 is Msg3, sent on MAC-NR UL-SCH (PUSCH) at SFN 203, slot 9, with Context RNTI 0x3557 (13655), the Temporary C-RNTI from the RAR. The 6-byte CCCH SDU (LCID 52) carries an RRCSetupRequest with a 39-bit random UE identity (a78e9a839e) and establishmentCause mo-Signalling. It was sent 48 slots after the RAR (199.1), which includes the 40-slot cellSpecificKoffset from SIB19.

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
> Ans : Yes. The Context RNTI of frame 14468 is 0x3557 (13655), the same Temporary C-RNTI assigned in the RAR (frame 14461). This shows that the UE accepted the RAR for its preamble (RAPID 4) and used its uplink grant and Temporary C-RNTI to send Msg3, so this RRCSetupRequest belongs to the same successful access attempt, not to one of the many failed ones in the capture.
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?
> Ans : No. RRCSetupRequest is only the UE's request, carrying a random identity and the establishment cause. Contention is not yet resolved, since another UE could have sent the same preamble and its own Msg3, and the gNB has not yet configured SRB1. The UE still needs Msg4 (RRCSetup with a Contention Resolution identity matching its Msg3) and must send RRCSetupComplete. In this NTN capture, the risk is even clearer: the gNB answered many mis-detected preambles with RARs whose Msg3 never arrived (RA failed at state WAIT_Msg3 in the gNB log).

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number          = 14469
Context RNTI                   = 0x3557 (13655)
rrc-TransactionIdentifier      = 1
Contention Resolution present  = Yes (UE Contention Resolution Identity = 1a78e9a839e6)
SRB identity                   = 1
```

![Task4_Msg4_RRCSetup](Lab6_image/Task4_Msg4_RRCSetup.png)
> Frame 14469 is Msg4, sent on MAC-NR DL-SCH to RNTI 0x3557 (13655) at SFN 204, slot 8, the same time at which the UE logged 4-Step RA procedure succeeded (ue.log:3538, [204.8]). The MAC PDU carries the UE Contention Resolution Identity 1a78e9a839e6, which echoes the Msg3 CCCH SDU including the random identity a78e9a839e, and a DL-CCCH RRCSetup with rrc-TransactionIdentifier 1 that adds SRB1 (srb-Identity 1) and provides the masterCellGroup configuration (RLC bearer, MAC, physical-layer, and SpCell settings).

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
> Ans : It is sent from the gNB to the UE (Direction: Downlink, MAC-NR DL-SCH). It is Msg4, the last message of the four-step Random Access procedure, and at the same time the gNB's answer to the RRCSetupRequest in Msg3.
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?
> Ans : The gNB completes Random Access and starts the RRC connection in one transport block. At the MAC layer, the UE Contention Resolution Identity (1a78e9a839e6) copies the UE's Msg3, so the UE knows the gNB accepted its Msg3 and not another UE's; contention is resolved and the Temporary C-RNTI 13655 becomes its C-RNTI. At the RRC layer, the RRCSetup (rrc-TransactionIdentifier 1) configures SRB1 for dedicated signalling, and masterCellGroup provides the UE-specific RLC, MAC, and physical-layer configuration. The UE applies this configuration, enters RRC_CONNECTED, and replies with RRCSetupComplete on SRB1.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 15553
Context RNTI                  = 0x3557 (13655)
rrc-TransactionIdentifier     = 1
selectedPLMN-Identity         = 1
```

![Task4_RRCSetupComplete](Lab6_image/Task4_RRCSetupComplete.png)
> Frame 15553 is RRCSetupComplete, sent on MAC-NR UL-SCH with Context RNTI 0x3557 (13655). It travels on SRB1 (LCID 1) through RLC AM and PDCP (SN 0, direction uplink, plane signalling) as a UL-DCCH message. Because the uplink grant was small, RLC split the 38-byte SDU into 6 segments (frames 15547 and 15553, SO 0–32); Wireshark reassembled them in this frame. The message has rrc-TransactionIdentifier 1 and selectedPLMN-Identity 1, and carries a NAS Registration Request in dedicatedNAS-Message. gNB log line 7976 confirms reception: Received RRCSetupComplete (RRC_CONNECTED reached).

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
> Ans : Yes. The RNTI 0x3557 (13655) is the Temporary C-RNTI assigned in the RAR (frame 14461) and used in Msg3 (frame 14468) and Msg4 (frame 14469), and the rrc-TransactionIdentifier 1 matches the RRCSetup in frame 14469. This proves that frame 15553 comes from the same UE and the same access attempt, and that it completes exactly the RRCSetup procedure started in frame 14469. In a capture with hundreds of failed attempts, this identifier chain is what links the right messages together.
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?
> Ans : RRCSetupComplete completes the RRC Connection Setup procedure (RRCSetupRequest → RRCSetup → RRCSetupComplete). No, 5GC Registration is not complete: the dedicatedNAS-Message only carries the UE's first Registration request, which the gNB forwards to the AMF. Registration still requires authentication, security mode control, and a Registration Accept from the AMF. In this experiment, it actually could not succeed, because the IMSI in ue.conf (2089900007487) is not provisioned in the local 5GC.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 3538
Received NR_RRCSetup          = line 3539
State = NR_RRC_CONNECTED      = line 3541
Generating RRCSetupComplete   = line 3544
```

![Task4_uelog](Lab6_image/Task4_uelog.png)
> UE log lines 3538–3544 close the successful access chain for RNTI 0x3557: contention-based RA succeeds at [204.8], the same SFN/slot as Msg4 (frame 14469); the UE then receives RRCSetup on DL-CCCH (SRB0), enters NR_RRC_CONNECTED, and generates a 32-byte RRCSetupComplete on UL-DCCH (SRB1), which matches the 38-byte RLC SDU (2-byte PDCP header + 32-byte RRC + 4-byte MAC-I) reassembled in frame 15553.

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
> Ans : It is a MAC-layer event: it proves that Msg1–Msg4 completed and that contention was resolved in the UE's favour, so the Temporary C-RNTI became its C-RNTI. The RRC connection still requires the UE to process RRCSetup, configure SRB1, and send RRCSetupComplete, and the gNB must receive it. An earlier trial run of this experiment shows this gap: Random Access succeeded, but RRCSetupComplete never reached the gNB because only its last RLC segment was received, so the gNB never reported RRC_CONNECTED. In this run, gNB log line 7976 (Received RRCSetupComplete (RRC_CONNECTED reached)) provides the missing proof.
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?
> Ans : It proves that the UE applied the RRCSetup configuration and established an RRC connection with the gNB: SRB1 is active, the UE has a dedicated C-RNTI and cell group configuration, and the gNB holds its context. It does not prove 5GC Registration or PDU Session establishment. Those are NAS procedures with the AMF and SMF that only start with the Registration Request carried in RRCSetupComplete, and they are outside the scope of this lab. In this experiment, Registration could not succeed anyway, because the IMSI in ue.conf (2089900007487) is not provisioned in the local 5GC.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO channel SAT_LEO_TRANS, 600 km orbit (ue.log:70-76)<br/>prop_delay 20 ms (ue.log:78), DL delay 18.885 ms, Doppler +57.34 kHz (ue.log:86)
    Note over UE: RRC_IDLE
    Note over UE: Cell search / initial sync, PCI 0 (ue.log:99, resync before success ue.log:3514)
    gNB-->>UE: MIB (frame 15551, BCH): where to find SIB1 (CORESET 0 / SearchSpace 0)
    gNB-->>UE: SIB1 (frame 15552, DL-SCH): cell access, RACH config, schedules SIB19
    gNB-->>UE: SIB19 (frame 14453, epoch SFN 193): ephemeris, ta-Common, k_offset 40
    Note over UE: Apply SIB19: k_offset 40 ms, total TA 28.353 ms (ue.log:3525-3528)
    UE->>gNB: Msg1 PRACH, preambleIndex 4 at 198.4 (ue.log:3531, tracer frame 14460 RAPID 4)
    gNB-->>UE: Msg2 RAR (frame 14461, at 199.1): RAPID 4, TA 0, Temp C-RNTI 13655
    UE->>gNB: Msg3 RRCSetupRequest (frame 14468, at 203.9, 48 slots after RAR): randomValue, mo-Signalling
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution (frame 14469, at 204.8): SRB1, TID 1
    Note over UE: 4-Step RA succeeded (ue.log:3538), Received NR_RRCSetup (ue.log:3539)
    Note over UE: NR_RRC_CONNECTED (ue.log:3541)
    UE->>gNB: RRCSetupComplete (frame 15553, SRB1, TID 1, ue.log:3544): carries NAS Registration Request
    Note over gNB: Received RRCSetupComplete, RRC_CONNECTED reached (gnb.log:7976)
```

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names |MIB/SIB1 → Msg1 → RAR → RRCSetupRequest → RRCSetup + Contention Resolution → RRCSetupComplete|Same messages in the same order and with the same names, plus SIB19 before Msg1|Same|Frames 14460 → 14461 → 14468 → 14469 → 15553; ue.log:3531–3544|
| System information the UE must read |MIB + SIB1|MIB + SIB1 + SIB19 (ephemeris, ta-Common, k_offset), scheduled via si-SchedulingInfo-v1700 in SIB1|Different|Frames 15551, 15552, 14453; ue.log:3525 `Found SIB19`|
| Timing relationship between Msg2 and Msg3 |RAR 554.10 → Msg3 554.19: 9 slots (≈4.5 ms, numerology 1), k2 only|RAR 199.1 → Msg3 203.9: 48 slots (48 ms, numerology 0) = k2 + k_offset 40|Different|Frames 14461/14468; SIB19 cellSpecificKoffset 40 ↔ ue.log:3528 k_offset = 40 ms|
| Number of Msg1 transmissions |1 (preambleIndex 16, attempt 0)|613 before success; the successful one is preambleIndex 4 at 198.4. Earlier RARs had RAPIDs that differed from the preambleIndex|Different|ue.log:3531 (and wc -l = 613); tracer frame 14460 RAPID 4; repeated doesn't match the intended RAPID|
| Source of the timing advance |RAR TA command only (TA 0, since rfsim has no propagation delay)|UE pre-compensates from SIB19 (ta-Common + ephemeris): 28.353 ms / 217721 samples; RAR TA (0) only corrects the residual; later closed-loop TA MAC CEs|Different|ue.log:3528; SIB19 frame 14453 ta-Common 3481491; RAR frame 14461 TA 0; DL-SCH TA=22/31 MAC CEs after Msg4|
| Final RRC state |NR_RRC_CONNECTED	|NR_RRC_CONNECTED|Same|ue.log:3541; gnb.log:7976|

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
> Ans :
> - **Message sequence and final RRC state:** no difference. The same four-step RA and RRC Setup messages occur in the same order and end in the same state.
> - **System information:** the only addition at the protocol level, but it is new broadcast content rather than a new access step. SIB19 is an additional Rel-17 system information block that the UE reads before RA; it does not change how Msg1–Msg4 or RRCSetupComplete work.
> - **Msg2→Msg3 timing:** a parameter/timing difference. The same Msg3 scheduling rule is used, just with the extra cellSpecificKoffset of 40 slots added to k2.
> - **Number of Msg1 transmissions:** a channel effect. The retransmission mechanism (preambleTransMax, retry on RAPID mismatch) is the same as in Lab 5; the satellite delay and residual timing error simply made it happen far more often.
> - **Source of the timing advance:** a parameter/timing difference. The RAR still carries a TA command and the gNB still sends TA MAC CEs; NTN only adds UE-side pre-compensation computed from SIB19 parameters.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.
> Ans : Yes. In both labs, RRC_CONNECTED proves that Random Access succeeded, the UE applied RRCSetup, SRB1 is active, the UE has a C-RNTI (0xf21e in Lab 5, 0x3557 in Lab 6), and the gNB holds its context. In neither lab does it prove 5GC Registration, authentication, or a PDU session; those NAS procedures only begin with the Registration Request carried in RRCSetupComplete. The one practical difference in Lab 6 is that the connection must be maintained over a link with changing delay and Doppler, so the UE keeps updating its timing and frequency compensation (SIB19 validity 5 s, continuous TA MAC CEs). In Lab 6, Registration could not succeed anyway, because the IMSI in ue.conf is not provisioned in the local 5GC.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |