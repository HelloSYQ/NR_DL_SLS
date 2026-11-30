# NR Uplink Link-Level and System-Level Simulators — Design

Status: **design only, nothing implemented** (2026-11-30). It builds on
`nrdlsim` at the commit `nrsls` pins (`62d8da6`; the LLS default branch,
`771ff6b`, differs from it only in notebooks) and on `nrsls` at `910a8b2`.
The downlink counterpart is [module-plan.md](module-plan.md).

Goal: a PUSCH link-level simulator (LLS) and a multi-cell uplink
system-level simulator (SLS). They should reuse as much of the downlink pair
as the physics allows, and produce the uplink KPIs: user and cell spectral
efficiency, 5th-percentile user SE, interference over thermal (IoT), UE
transmit power, and UPT under FTP traffic. The first validation target is the
TR 37.910 uplink self-evaluation on the Dense Urban-eMBB A set-up that
`du-a` already models (§5.2).

Reference specs:
- TS 38.211 §6.3.1 (PUSCH: transform precoding 6.3.1.4, UL codebook
  6.3.1.5), §6.4.1.1 (PUSCH DM-RS), §6.4.1.4 (SRS).
- TS 38.212 §6.2 (UL-SCH).
- TS 38.213 §7.1 (PUSCH power control), §7.3 (SRS power control).
- TS 38.214 §6.1 (PUSCH procedures, MCS Tables 6.1.4.1-1/-2, TBS 6.1.4.2).
- TS 38.101-1 §6.2 (UE power class, MPR).
- TS 38.104 §8.2 (PUSCH performance requirements).
- ITU-R M.2412, TR 37.910.

---

## 1. What changes from downlink to uplink

| Aspect | Downlink (built) | Uplink (to build) |
|---|---|---|
| Transmitter → receiver | gNB 32T → UE 4R | UE 1, 2 or 4 T (power class 3, 23 dBm in total) → gNB 32R (or more) |
| Transmit power | fixed total per carrier, spread evenly over all RBs | set per UE and allocation by power control and capped at P_CMAX; a power-limited UE's PSD falls as it gets more PRBs |
| Waveform | CP-OFDM | CP-OFDM, or DFT-s-OFDM (transform precoding: rank 1, contiguous PRBs, optional π/2-BPSK) |
| Precoding | SVD / Type-I / eType-II from the UE's report | wideband TPMI from a small codebook chosen by the gNB on SRS (codebook-based), or SRI over UE-precoded SRS (non-codebook, TDD); SVD as the ideal reference |
| Link-adaptation input | UE reports CQI, gNB maps it back to SINR | gNB measures SINR itself on SRS: no CQI quantisation, no report payload |
| Interference | from the gNBs of the K strongest cells, whose precoders are known in the slot | from the UEs of other cells scheduled on the same RBG; the set changes every slot and RBG |
| Receiver | UE MMSE-IRC on 4 antennas | gNB MMSE-IRC on 32 ports: a 32 × 32 interference covariance with strong spatial structure |
| HARQ | synchronous, with an asynchronous option (`harq_mode`) | asynchronous and adaptive (scheduled by DCI 0_x) |
| Extra KPIs | — | IoT, UE transmit power and the power-limited share |

---

## 2. What the uplink reuses

### 2.1 From the LLS (`nrdlsim`)

| `nrdlsim` module | Uplink use | Change needed |
|---|---|---|
| `ldpc.py` (CRC, segmentation, base graph, rate matching, encode/decode) | UL-SCH is the same LDPC chain (TS 38.212 §6.2) | none (scrambling is not modelled, as in DL) |
| `tbs.py` | PUSCH TBS (TS 38.214 §6.1.4.2 uses the §5.1.3.2 procedure) | none |
| `mcs_tables.py` | CP-OFDM PUSCH uses Tables 5.1.3.1-1/2/3 | **add** Tables 6.1.4.1-1/-2 (transform precoding, with π/2-BPSK) |
| `modulation.py`, `link_abstraction.py` | soft demapping, BICM, MIESM, BLER waterfall | **add** Qm = 1 (π/2-BPSK): `_build_constellation` assumes an even Qm. **Add** the DFT-s-OFDM compression (§3.3) next to MIESM |
| `resource_grid.py` | DM-RS RE accounting | **PUSCH variant**: DM-RS positions of TS 38.211 §6.4.1.1.3. With transform precoding, DM-RS symbols carry no data |
| `channel_models.py` (TDL, CDL) | the same channel | none: build it with the gNB as transmitter and transpose, H_UL(f) = H_DL(f)ᵀ. This keeps the CDL angle convention and the Doppler term |
| `receiver.py` (`batch_mmse_sinr(_est)`, `cancelled_sinr`, `estimate_channel_from_dmrs`) | gNB MMSE with many receive ports; estimation error | **add** a coloured-interference input (IRC) at link level, and an SRS estimate with its own density and SNR |
| `csi.py` (`CSIFeedbackChannel`) | ageing of the SRS measurement (period + processing delay) | none; `compute_csi` is replaced by the gNB-side selection (§3.3) |
| `scheduler.py` (OLLA) | gNB OLLA | an SINR-domain entry point (no CQI step) |
| `ofdm.py` | waveform path | **add** DFT spreading for the waveform-level DFT-s-OFDM check (PAPR, EVM) |
| `link_simulator.py` | template of the per-slot loop | new `NRUplinkSimulator`, returning the same `SNRPointResult` |

### 2.2 From the SLS (`nrsls`)

| `nrsls` piece | Uplink use |
|---|---|
| `topology/`, `propagation/`, `engine/drop.generate_drop` | unchanged. One drop serves both directions: same layout, LOS, pathloss, O2I, LSPs, clusters |
| `antenna/array.py`, `propagation/fast_fading.channel_batch` | the UL channel of a link is the transpose of its DL channel, (F, U, S) → (F, S, U). The gNB receives through the same TXRU virtualisation |
| `engine/fullbuffer._links` (each UE: serving + K strongest cells) | also the UL explicit-interference set: gNB c hears UE u explicitly if and only if c is in `links(u)` (§4.4) |
| `coupling_gain_db` (C, U) | per-port coupling gain. It gives the wideband rest interference at each gNB, and the pathloss estimate for power control (−CG to the serving cell) |
| `link/link_budget.noise_power_dbm` | with a new `bs_noise_figure_db` (M.2412 Dense Urban A: 5 dB) |
| `phy/sinr.whitening`, `mmse_sinr`, `capacity` | gNB MMSE-IRC, with 32-dimensional whitening |
| `mac/link_adaptation.LinkAdaptation` | `select_mcs` already takes sub-band SINRs, so no CQI is needed. OLLA per codeword and rank, fast and warm start all carry over |
| `engine/link.py` (`decode_tb` with a given SINR, `harq_units`, `retransmission`) and the `harq_mode='async'` logic | UL TB steps and HARQ. DFT-s-OFDM passes the post-IDFT SINR spread over the REs (§4.8) |
| FTP model 1 / 3 buffers in `fullbuffer.py` | UL buffers (ideal buffer status reports) |
| `engine/single_link.py`, `validation/lls.py` | template of the UL LLS ↔ SLS regression |
| `metrics/`, `plots/` | unchanged |

**The main gap.** `engine/fullbuffer.run_full_buffer_drop` is one function of
about 1000 lines. An uplink loop would share its first ~150 lines (drop,
explicit links, cluster gathering, frequency grid, channel synthesis) and its
HARQ, proportional-fair (PF) and FTP bookkeeping. Phase U0 (§6) moves these
into shared helpers before any uplink code is written, so the uplink does not
fork the downlink.

---

## 3. Uplink LLS

### 3.1 Where it lives

Recommended: in the same repository as the downlink LLS (`HelloSYQ/Claude`),
as a subpackage `nrdlsim/ul/` that imports the shared modules. Then `nrsls`
pins one commit for both directions. Reasons:
- Most of the chain is shared.
- The calibration in the LLS's `docs/calibration.md` already runs TS 38.104
  PUSCH cases on the downlink chain, by symmetry.
- A fix to the abstraction then reaches both directions.

The alternative is a separate `nrulsim` package that depends on `nrdlsim`
(open decision 1).

```
nrdlsim/ul/
  config.py               PUSCHConfig, SRSConfig, UEPowerConfig, ULSimConfig
  mcs_tables.py           TS 38.214 Tables 6.1.4.1-1/-2 (transform precoding, pi/2-BPSK)
  dmrs.py                 PUSCH DM-RS positions and RE accounting (TS 38.211 6.4.1.1)
  transform_precoding.py  DFT spreading (6.3.1.4): bit-true path and the post-IDFT SINR
  codebook.py             UL TPMI codebook (6.3.1.5), coherence subsets, rank/TPMI selection
  power.py                P_CMAX / MPR, port power scaling, PUSCH and SRS power (TS 38.213 7.1.1, 7.3.1)
  receiver.py             gNB MMSE / MMSE-IRC over n_rx ports; DM-RS and SRS estimation error
  link_adaptation.py      gNB rank / TPMI / MCS from SRS; OLLA in the SINR domain
  link_simulator.py       NRUplinkSimulator.run_point / run
```

### 3.2 Per-slot chain

```
H_DL(f, t) from CDLChannel / TDLChannel (gNB as tx); H_UL = H_DL^T     [n_rb, n_rx_gNB, n_tx_UE]
SRS occasion (every srs_period slots): gNB estimate H^ (SRS density and SNR)
    -> rank, TPMI (or SVD precoder), per-RB SINR; usable srs_delay slots later
scheduler: a new TB, or an adaptive retransmission (asynchronous; rank, MCS, TBS kept)
UE:  TBS -> UL-SCH coding -> modulation -> layer mapping -> [transform precoding]
     -> TPMI precoding with the port power scaling
gNB: DM-RS channel estimate -> MMSE(-IRC) per RE
     CP-OFDM:    per-RE SINR -> MIESM -> BLER      (or bit-true LDPC)
     DFT-s-OFDM: post-IDFT SINR per layer -> BLER  (or bit-true)
HARQ chase combining -> OLLA on first transmissions -> spectral efficiency
```

**SNR definition**: as in the downlink, the total transmitted Es/N0 per RE at
one gNB receive port, before any array gain. It is summed over the UE ports,
so rank and port count do not change the transmitted power.

**Power control and the SNR sweep.** Power control sits outside the LLS SNR
sweep. The LLS keeps only the part of it that changes the link itself: the
Rel-15 port scaling. A TPMI that leaves ports idle loses their power (§3.3).
MPR only shifts the SNR axis at link level, so it is applied in the SLS.

### 3.3 Modules

**`config.py`.**
- `PUSCHConfig`: layers, PRBs, symbols, MCS table, `transform_precoding`,
  DM-RS (type, additional positions, CDM groups without data),
  `tx_scheme = 'codebook' | 'non_codebook' | 'svd'`, codebook subset
  (coherence), full-power mode, xOverhead.
- `SRSConfig`: ports, period, comb, bandwidth, delay.
- `UEPowerConfig`: power class, MPR on or off.
- `ULSimConfig` composes these with the existing `CarrierConfig`,
  `AntennaConfig` (tx = UE, rx = gNB in the uplink), `ChannelConfig` and
  `HARQConfig`.

**`transform_precoding.py`: DFT-s-OFDM.**
- **Conditions:**
  - rank 1;
  - M_RB = 2^a · 3^b · 5^c, contiguous (resource allocation type 1);
  - DM-RS type 1, no data on the DM-RS symbols.
- **Bit-true path:**
  1. Each symbol takes a 12·M_RB-point DFT of the layer's modulation
     symbols and maps it onto the allocated subcarriers.
  2. At the gNB, each subcarrier gets an unbiased MMSE equaliser.
  3. An IDFT follows, then LLRs with the post-IDFT noise variance.
- **Abstraction.** Let γ_k be the post-MMSE SINR of a layer on subcarrier k.
  After the IDFT every RE of the symbol has the same SINR,

      γ_DFT = 1 / mean_k(1 / (1 + γ_k)) − 1.

  The TB's BLER is the AWGN waterfall at the MIESM of these values. They are
  constant within a symbol and can vary between symbols with Doppler.
- **HARQ combining.** Chase combining adds post-IDFT SINRs, i.e. LLR
  combining. Combining before the IDFT is an option (open decision 6).
- **π/2-BPSK.** It needs the constellation and a Qm = 1 BICM table (one real
  dimension). Its PAPR benefit shows up only through MPR, in the SLS.

**`codebook.py`: uplink precoding.**
- **TPMI tables:** TS 38.211 Tables 6.3.1.5-1 to -7.

  | Ports | Rank | TPMIs | Table |
  |---|---|---|---|
  | 2 | 1 | 6 | 6.3.1.5-1 |
  | 2 | 2 | 3 | 6.3.1.5-4 |
  | 4 | 1 | 28 | 6.3.1.5-2 with, 6.3.1.5-3 without transform precoding |
  | 4 | 2 | 22 | 6.3.1.5-5 |
  | 4 | 3 | 7 | 6.3.1.5-6 |
  | 4 | 4 | 5 | 6.3.1.5-7 |

  The subsets follow the UE capability: fully + partially + non-coherent,
  partially + non-coherent, or non-coherent.
- **Selection at the gNB:**
  - For every allowed rank and TPMI, compute the sum over frequency of
    `sinr.capacity` of the whitened effective channel, with the port power
    scaling applied. Keep the best (rank, TPMI).
  - Rel-15 TPMI is wideband.
- **Non-codebook (TDD):**
  - The UE derives up to 4 precoders from its own DL estimate (reciprocity)
    and sends one SRS resource per layer.
  - The gNB picks the SRIs, i.e. the rank and which resources.
- **Ideal reference** (`'svd'`): the SVD of the gNB-whitened UL channel.

**`power.py`: UE power.**
- **Maximum power:** P_CMAX = 23 dBm (power class 3) minus the MPR of
  TS 38.101-1 §6.2.2, which depends on waveform, modulation and allocation.
- **PUSCH power:** P_PUSCH = min(P_CMAX, P0 + 10·log10(2^μ · M_RB) + α·PL +
  Δ_TF + f) (TS 38.213 §7.1.1).
  - Δ_TF = 0 (deltaMCS not configured).
  - f is the closed-loop TPC state.
- **Port split** (codebook-based, Rel-15): scale by the number of ports with
  non-zero power over the number of SRS ports, then split equally over the
  non-zero ports. The Rel-16 full-power modes (`ul-FullPowerTransmission`)
  are options.
- **SRS power:** the same form with its own P0 and α (§7.3.1).

**`receiver.py`.**
- **MMSE:** over up to 64 or more receive ports, batched (the solve is
  rank × rank).
- **IRC at link level:** an optional interferer channel at a given INR, to
  measure the IRC gain.
- **Estimation error:**
  - DM-RS estimation error at the PUSCH DM-RS density.
  - The SRS estimate has its own comb, bandwidth and SNR.

**`link_adaptation.py`.**
- **SINR:** per RB, from the SRS estimate with the selected TPMI.
- **MCS:** highest MCS that fits that SINR minus the OLLA offset. No CQI
  table step.
- **Ageing:** through `CSIFeedbackChannel`, with a delay of the processing
  time plus the time since the SRS.

**HARQ.**
- Up to 16 processes and 4 transmissions, asynchronous and adaptive.
- For spectral-efficiency curves a single process is enough, as in the
  downlink LLS.

### 3.4 LLS validation

1. **Symmetry regression.** With CP-OFDM, one layer, no precoding and ideal
   channel estimation, the UL chain must equal the DL chain on the nine cases
   of the LLS's `docs/calibration.md` (same numbers with the same seeds).
2. **TS 38.104 §8.2.1 (PUSCH, CP-OFDM).**
   - Extend to the 4 and 8 Rx and 2-layer fixed reference channels.
   - The offset below the requirement should match the existing calibration:
     −3.4 dB mean, about 0.7 dB spread.
3. **TS 38.104 §8.2.2 (transform precoding).** The DFT-s-OFDM cases, in the
   same offset band.
4. **Bit-true against abstraction for DFT-s-OFDM**, like the existing LDPC
   check for CP-OFDM.
   - Proposed bar: within 0.5 dB at 10 % BLER on TDL-A/B/C.
5. **Unit tests:**
   - TPMI tables: counts, unit total power, coherence structure;
   - power-control spot values computed by hand;
   - the π/2-BPSK BICM curve equals the BPSK capacity;
   - DFT-s-OFDM on a flat channel equals CP-OFDM.

---

## 4. Uplink SLS

### 4.1 Layout

```
nrsls/
  config/scenario.py   + bs_noise_figure_db, ue_max_power_dbm, ue_tx_ports
  engine/common.py     (U0) drop, explicit links, channel synthesis; HARQ / PF / FTP bookkeeping
  engine/uplink.py     UplinkConfig, UplinkResult, run_uplink_drop
  engine/ul_link.py    UL TB steps: TPMI precoder, PSD, post-IDFT SINR
  mac/ul_power.py      open / closed-loop power control, PHR, P_CMAX / MPR (wraps nrdlsim.ul.power)
  mac/ul_scheduler.py  PF per RBG with power-limit handling; contiguous allocation for DFT-s-OFDM
  phy/ul_srs.py        SRS measurement: H^, interference covariance, rank / TPMI, per-RBG SINR
  validation/ul_lls.py UL LLS <-> SLS single-link regression
examples/run_uplink.py
docs/results-ul.md
```

### 4.2 Configuration (`UplinkConfig`, defaults for `du-a`)

- **Slots and channel:** as `FullBufferConfig`: `n_slots`, `warmup_slots`,
  `k_interferers` = 8, `rb_step`, `rbg_size`, `channel_update_slots`.
- **UE transmit ports:** `ue_tx_ports` = (0, 2), the co-located cross-polar
  pair of the 4-port UE (port order p·N·M + n·M + m). All four ports for
  4Tx.
- **Precoding and waveform:**
  - `max_rank` up to the transmit ports;
  - `tx_scheme`: `'codebook'` (FDD default), `'non_codebook'` (TDD) or
    `'svd'`;
  - `codebook_subset`;
  - `waveform`: `'cp-ofdm'`, `'dft-s-ofdm'`, or `'switch'` (DFT-s-OFDM when
    power-limited).
- **Power control:**
  - `p0_dbm`, `alpha`; `closed_loop` (TPC toward a target SINR);
  - `p_cmax_dbm` = 23, `mpr` (on or off), `full_power_mode`.
- **SRS:**
  - `srs_period_slots`, `srs_delay_slots`; default: the DL CSI period and
    delay of the study being compared;
  - `srs_estimation` (`'ideal'` or an SNR-dependent error);
  - `interference_estimate` (`'slot'` or `'ewma'`, with a window).
- **Scheduler:** `power_limit` (`'cap'` or `'free'`, §4.7), PF window.
- **Link adaptation:** target BLER, OLLA parameters (as now).
- **HARQ:** 4 transmissions, `harq_rtt_slots`, asynchronous.
- **Resources:** `pusch_symbols`, DM-RS, `overhead_re_per_prb`.
- **Traffic:** full buffer, FTP 1 / 3.

### 4.3 Simulation loop

```
d = generate_drop(cfg, rng, keep_clusters=True)        # the same geometry as DL
cells = _links(d, K)                                    # (U, 1+K): serving + K strongest
rev[c] = {(u, j): cells[u, j] == c}                     # who gNB c hears explicitly
h = channels(t) -> (U, 1+K, F, n_u, n_s), unit power;   UL link (u -> cells[u, j]) = h[u, j]^T
g[u, j] = 10^(-loss/10) / N0_gNB                        # per RE, gNB noise figure
for slot in range(warmup + T):
    traffic arrivals (FTP)
    SRS occasions: H^, R^ -> rank, TPMI, per-RBG SINR; usable srs_delay slots later
    per cell: due retransmissions (asynchronous, adaptive), then PF per RBG with power-limit handling
              -> UE, RBGs, M_RB, P_PUSCH, per-port PSD, MCS
    per gNB and frequency point: R_c = explicit interferers + (1 + rest_c) I          (section 4.4)
    per TB:   G = R_c^(-1/2) H^T W sqrt(p) -> MMSE-IRC SINR -> CP-OFDM: MIESM, or
              DFT-s-OFDM: post-IDFT -> BLER -> ACK/NACK
    OLLA, HARQ, PF averages, closed-loop TPC; KPIs after the warm-up
```

As in the downlink there are two passes per slot. Every cell schedules first.
The SINRs are then computed from the transmissions actually made in that
slot.

### 4.4 Interference at the gNB

- **Explicit part.** gNB c hears the links in `rev[c]`. These are the UEs
  that have c among their serving + K strongest cells: the same channels the
  downlink computes, transposed. On frequency point f, for the UEs of other
  cells scheduled on f's RBG:

      R_c(f) = Σ p_u(f) H_uc(f) W_u W_uᴴ H_uc(f)ᴴ + (1 + rest_c(f)) I.

- **Rest.** The wideband power of the scheduled UEs outside the explicit
  set:

      rest_c,b = Σ_u p_u,b CG(c, u) / N0,

  i.e. one (C × U) · (U × n_rbg) product per slot, with the explicit links
  masked out.
- **Units.** Everything is in units of the gNB noise per RE (the BS noise
  figure).
- **Within a cell.** SU-MIMO gives one UE per RBG and cell, so there is no
  interference inside a cell; MU-MIMO comes later.
- **Size.** Each UE has K = 8 explicit non-serving links. With every cell
  scheduling one UE per RBG, a gNB therefore sums about 8 explicit
  interferers per RBG.

### 4.5 Power control

- **Pathloss estimate:** −CG to the serving cell. Like an RSRP-based
  estimate, it includes the BS port gain.
- **Allocation:** P_PUSCH is computed per allocation, with PSD = P_PUSCH /
  (12·M_RB). It is split over the ports as the TPMI requires (§3.3).
- **Closed loop:** optional. TPC accumulation (±1 dB steps) toward a target
  SINR.
- **P0 and α.** M.2412 does not set them, and the TR 37.910 companies give
  theirs in an attachment that is not in this repository (§5.2). The plan:
  1. Sweep α ∈ {0.6, 0.7, 0.8, 0.9, 1.0}. Choose P0 per α so that the median
     UE is not power-limited and the cell-edge UE is at P_CMAX.
  2. Report the pair used, as the companies did.

  This trade-off between IoT, mean SE and cell edge is the uplink's main
  tuning knob, and should be part of the results, not hidden in a default.

### 4.6 SRS, rank / TPMI and link adaptation

- **What the gNB measures.** At an SRS occasion it has the UE's channel Ĥ
  (ideal, or with SRS estimation error), plus an interference covariance R̂.
  R̂ is either:
  - `'slot'`: the covariance of the SRS slot itself. This is prone to the
    flash-light effect, which is stronger in UL than DL, because every
    neighbour cell schedules different UEs each slot;
  - `'ewma'` (default): a per-RBG exponential average over slots.
- **Rank and TPMI** (`'codebook'`): maximise the summed capacity of the
  whitened effective channel. `'svd'` takes the dominant right singular
  vectors instead.
- **Per-RBG SINR.** Computed with that precoder at a reference PSD. The
  scheduler rescales it by the PSD of the actual allocation (with power
  control the PSD depends on M_RB).
- **MCS.** `LinkAdaptation.select_mcs` on the allocation's per-RBG SINRs,
  minus OLLA, per UE and codeword. The CQI step of the downlink disappears.

### 4.7 Scheduler

- **Order:** due retransmissions first (asynchronous: they may move to other
  RBGs, as `harq_mode='async'` does today), then PF per RBG.
- **PF metric:** the rate at the PSD the allocation would have, over the PF
  average.
- **Power-limited UEs:**
  - `'cap'` (default): no more RBGs than keep P_PUSCH(M_RB) ≤ P_CMAX;
  - `'free'`: more RBGs at a lower PSD.
- **DFT-s-OFDM:** the best contiguous run per UE in PF order, with M_RB of
  the form 2^a · 3^b · 5^c.
- **Traffic:** with full buffer every UE always has data. With FTP 1 / 3 the
  gNB knows each UE's buffer (ideal BSR), using the existing file
  bookkeeping.

### 4.8 Link abstraction and HARQ

- **SINR:** per TB, the MMSE-IRC SINR per frequency point and layer of
  G = L_c⁻¹ H_ucᵀ W √p (`phy/sinr.mmse_sinr`).
- **CP-OFDM:** `link.decode_tb` with these SINRs, unchanged from the
  downlink.
- **DFT-s-OFDM:** the post-IDFT SINR per layer (§3.3), spread over the
  allocation's REs and passed to the same `decode_tb`. Its accumulator then
  combines after the IDFT, matching the LLS choice.
- **HARQ:** asynchronous, up to 4 transmissions, chase combining.

### 4.9 KPIs

- **Spectral efficiency:**
  - user SE: throughput over the UL channel bandwidth (10 MHz for `du-a`);
  - cell SE per TRxP;
  - 5th-percentile user SE.
- **Interference:** IoT per cell (mean interference over noise on used RBGs)
  and its CDF.
- **UE power:** the CDF of UE transmit power and the share of power-limited
  UEs.
- **Link behaviour:**
  - SINR CDF;
  - rank, TPMI and MCS distributions;
  - first-transmission BLER per codeword;
  - resource utilisation (RU), and UPT under FTP.

### 4.10 Cost

- **Channels:** the synthesis is that of the downlink, on the same links, so
  an uplink drop costs about what a downlink drop does.
- **New per-slot work:**
  - one n_rx × n_rx Cholesky per gNB and frequency point: 57 × 26 matrices
    of 32 × 32 for `du-a` with `rb_step` = 2;
  - the explicit interference sums (about 8 rank-1 or rank-2 updates per gNB
    and RBG).

  Both are small next to the channel synthesis.
- **Joint runs:** a DL and a UL run of the same drop can share one channel
  computation.

---

## 5. Validation

### 5.1 LLS ↔ SLS

**Single link.** One UE, no interference, white noise, on the `nrdlsim` CDL
channel. The UL SLS link (`validation/ul_lls.py`, the same TB, link-adaptation
and abstraction code as the system loop) must match
`NRUplinkSimulator.run_point`. The DL test (`tests/test_lls_regression.py`)
holds 4 % SE; the UL test should hold the same:
- across CP-OFDM and DFT-s-OFDM;
- across 1, 2 and 4 UE ports against 8 to 32 gNB ports;
- across −5 to 30 dB.

### 5.2 End-to-end benchmark: TR 37.910 Dense Urban A, uplink

TR 37.910 Table 5.4.1.2.1-2 (a), NR FDD, 10 MHz, 15 kHz, channel model A:

| Scheme | gNB config (M,N,P,Mg,Ng;Mp,Np) | Average [bit/s/Hz/TRxP] | 5th pct [bit/s/Hz] | Companies |
|---|---|---|---|---|
| 2x16 SU-MIMO | (8,8,2,1,1;1,8) | 7.69 | 0.25 | 4 |
| 2x32 SU-MIMO | (8,8,2,1,1;2,8) | 7.31 | 0.37 | 2 |
| 4x32 SU-MIMO | (8,8,2,1,1;2,8) | 9.88 | 0.42 | 2 |
| ITU-R M.2410 requirement | | 5.4 | 0.15 | |

**Which rows apply.** `du-a`'s gNB array is (8,8,2,1,1;2,8), so the 2x32 and
4x32 rows apply directly. 2x16 needs Mp = 1. With channel model B the
companies report 2x32 7.53 / 0.34 (3 companies) and 4x32 9.23 / 0.43 (2).
M.2412 sets UE power 23 dBm, BS noise figure 5 dB, UE element gain 0 dBi and
10 + 10 MHz FDD, but not the power control.

**Proposed criterion:**
- meet the requirement (5.4 / 0.15);
- lie within ±20 % of the company average.

Two or four companies per row is a thin reference, and their power-control
and overhead assumptions are in the TR's attachment `B.4.1_eMBB_SE.zip`,
which is not in this repository. With that attachment, the tolerance could be
set from the companies' spread, as `examples/benchmark.py` does for the
downlink.

**Large-scale part.** No uplink calibration data is in `refs/`. Coupling
gain is reciprocal, so the downlink calibration
([benchmark-suite.md](benchmark-suite.md)) covers the uplink large-scale
part; the uplink SINR has no published reference here.

---

## 6. Phased delivery

| Phase | Content | Exit criterion |
|---|---|---|
| **U0 – Shared engine** | Move the drop, explicit-link, channel-synthesis, HARQ, PF and FTP bookkeeping out of `fullbuffer.py` into `engine/common.py`; add `bs_noise_figure_db` | DL results bit-identical on fixed-seed configurations (as for earlier engine changes); `python -m pytest` passes |
| **U1 – LLS, CP-OFDM PUSCH** | `nrdlsim/ul`: config, PUSCH DM-RS accounting, gNB MMSE over many ports, SRS-based link adaptation, asynchronous HARQ | symmetry regression identical to the DL chain; TS 38.104 §8.2.1 (2/4/8 Rx) within the existing calibration band |
| **U2 – LLS, DFT-s-OFDM** | transform precoding (bit-true and abstraction), π/2-BPSK, Tables 6.1.4.1-1/-2 | abstraction within 0.5 dB of bit-true; TS 38.104 §8.2.2 within the band |
| **U3 – LLS, precoding and power** | TPMI codebook with coherence subsets, non-codebook SRI, Rel-15 port scaling and Rel-16 full power, MPR table | unit tests against the spec tables; rank and TPMI gains on CDL |
| **U4 – SLS, full-buffer SU-MIMO uplink** | `run_uplink_drop`: power control, SRS link adaptation, explicit gNB interference, PF, IoT and power KPIs | UL LLS ↔ SLS regression within 4 %; TR 37.910 2x32 and 4x32 on `du-a` meet §5.2 |
| **U5 – SLS extensions** | DFT-s-OFDM and waveform switching, closed-loop power control, interference averaging, FTP 1 / 3 traffic | UPT against RU curves; the power-control sweep documented |
| **U6 – Later** | UL MU-MIMO, TDD (slot pattern, non-codebook, a joint DL + UL drop), more gNB ports | per feature |

---

## 7. Testing

- **Unit tests:**
  - TPMI tables (counts, unit power, coherence structure);
  - the power-control formula against hand-computed values, P_CMAX capping,
    Rel-15 port scaling;
  - DFT-s-OFDM:
    - post-IDFT SINR equals the per-RE SINR on a flat channel;
    - it never exceeds the CP-OFDM MIESM on a selective one;
    - M_RB 2^a·3^b·5^c enforcement;
  - the π/2-BPSK BICM table;
  - the reverse link table (every explicit DL link appears once in some
    `rev[c]`);
  - the rest interference against a brute-force sum;
  - IRC SINR equals MMSE SINR with white interference.
- **Regression tests:**
  - the UL symmetry test against the DL chain (§3.4);
  - the UL LLS ↔ SLS single link (§5.1);
  - determinism under a fixed seed;
  - serial and parallel drops identical;
  - DL bit-identical after U0.

---

## 8. Open decisions (defaults proposed)

1. **Where the UL LLS lives**: a subpackage `nrdlsim/ul` in the existing LLS
   repository (proposed), or a separate `nrulsim` package depending on
   `nrdlsim`.
2. **Where the UL SLS lives**: in `nrsls`, sharing the drop and channels with
   the downlink (proposed), even though the repository is named
   `NR_DL_SLS`; or a separate package.
3. **First target**: Dense Urban A, FDD 10 MHz, codebook-based CP-OFDM,
   2x32 and 4x32 SU-MIMO (proposed: it matches `du-a` and §5.2); or TDD
   20 MHz with non-codebook precoding.
4. **Power control**: an (α, P0) sweep with the chosen pair reported
   (proposed), or a fixed default.
5. **Interference estimate for link adaptation**: exponentially averaged
   (proposed), or the SRS slot's own.
6. **DFT-s-OFDM HARQ combining**: after the IDFT, as LLR combining
   (proposed), or before it.
