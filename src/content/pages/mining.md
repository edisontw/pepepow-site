---
title: "Mining"
description: "Mine PEPEW with current HooHash V110 software, pool references, setup steps, HiveOS guidance, and practical safety checks."
date: "2020-04-13 11:18:48"
updated: "2026-12-27T00:00:00Z"
slug: "mining"
categories: []
tags: []
legacy_url: "https://pepepow.org/mining/"
source_url: "https://pepepow.org/mining/"
status: "draft"
featured: false
migration_review: true
---

## Mine PEPEW and help secure the network

Mining is how PEPEPOW turns computational work into new blocks and network security. Miners compete to find valid blocks, help confirm transactions, and receive the applicable PEPEW block reward when they succeed.

You can participate with supported CPU or GPU hardware, either through a pool or other current mining infrastructure. The sections below focus on today’s HooHash V110 setup rather than older Memehash or XelisV2 instructions.

## December 2026 mining update

**Important miner upgrade — 13 December 2026:** Foztor v1.5.2 is a documented baseline; see the new hooXpu website for current releases. It adds optional same-GPU PEPEPOW + MCA dual mining. The earlier v1.5.0 release fixed a critical bug in PEPEPOW Stratum handling. Miners reported invalid shares with the previous release, including on Zpool. Upgrade before continuing production mining, then verify accepted and rejected shares on your pool dashboard. Local hashrate alone does not establish that work is being accepted.

The preceding v1.4.31 release introduced a new terminal user interface (with `--no-tui` to disable it) and performance improvements for AVX2, AVX512 and NVIDIA SM70, SM86, SM89 and SM120 architectures. Use v1.5.2 rather than v1.4.31; the Stratum fix was introduced in v1.5.0. These release details are from Foztor's developer announcements.

Recent miner optimizations have significantly improved GPU performance on HooHash V110. Consumer-grade GPUs can now achieve high hashrates without strong FP64 hardware performance.

The [PEPEPOW Mining Update](/pepepow-mining-update/) reported an increase in network hashrate from approximately 100 MH/s to 460 MH/s. These are figures from the December 2026 announcement, not live network measurements. Actual hashrate fluctuates; see [MiningPoolStats](https://miningpoolstats.stream/pepepow) for current estimates.

CPU mining remains supported, but a higher network hashrate can reduce the expected rewards for miners whose own hashrate has not increased. Actual profitability depends on hardware, electricity costs, network difficulty, pool fees and accepted shares.

**Pool operators:** consider adjusting initial share difficulty and variable difficulty (VarDiff) for higher-hashrate GPUs while preserving accessible difficulty settings for CPU and other low-hashrate miners.

## How mining works

### How Mining Works

PEPEPOW miners perform HooHash V110 Proof-of-Work computations and submit valid work to the network or a mining pool. A valid block extends the chain and earns the applicable block reward.

![](/media/legacy/2024/02/P-coin4-1.png)

### Mining Pools

Mining pools combine work from many miners so rewards can be distributed more regularly than solo mining typically allows. Each pool sets its own fees, payout policy, and connection details, so verify those terms before connecting.

### Mining Equipment

Foztor and FKFC provide mining software for different CPU and GPU environments. Choose the build that matches your hardware and operating system rather than reusing an older PEPEPOW miner package.

### Rewards

Successful blocks pay the applicable PEPEW block reward and transaction fees according to current network rules. Pool miners receive their share according to the pool’s payout method.

## PEPEPOW mining quick start

The recommended releases below reflect Foztor's v1.5.2 announcement dated 13 December 2026 and the FKFC GitHub v0.9.7 release published on 22 December 2026 (UTC), and subsequent developer announcements.

- **Algorithm:** HooHash V110 (PEPEPOW variant).
- **NVIDIA / CPU:** Foztor v1.5.2 (optional PEPEPOW + MCA dual mining; Stratum fix introduced in v1.5.0).
- **AMD:** FKFC Miner v0.9.7; Foztor also recommends Nightfall as an alternative for AMD.
- **PEPEPOW detection in Foztor miners:** v1.4.19 and later can automatically detect PEPEPOW from a valid PEPEPOW wallet address. The older `--pepepow` flag is no longer required for these releases.

### Miner Options and Downloads

| Hardware | Recommended miner | Release / download |
| --- | --- | --- |
| NVIDIA GPU (CUDA) | Foztor `hoo_gpu` | [v1.5.2](https://htn.foztor.net/hoo_gpu-1.5.2.tar.gz) |
| x86-64 CPU (AVX2) | Foztor `hoo_cpu` | [v1.5.2](https://htn.foztor.net/hoo_cpu-1.5.2.tar.gz) |
| NVIDIA GPU + x86-64 CPU | Foztor `hoo_xpu` | [Current hooXpu releases](https://hooxpu.foztor.net/) · [v1.5.2 archive](https://htn.foztor.net/hoo_xpu-1.5.2.tar.gz) |
| ARM64 CPU | Foztor `hoo_cpu_arm` | [Current ARM64 package](https://htn.foztor.net/hoo_cpu_arm.tar.gz) |
| AMD GPU | FKFC Miner | [v0.9.7 release](https://github.com/hempy420/fkfc-miner-releases/releases/tag/v0.9.7) |

See the [Foztor download page](https://htn.foztor.net/) and [FKFC release history](https://github.com/hempy420/fkfc-miner-releases/releases/) for subsequent updates. The ARM64 download URL is unversioned; confirm the installed version before mining. FKFC v0.9.7 reports a 1.9% PEPEW hashrate improvement on Radeon RX 6900 XT, with a 1% developer fee. Existing flight sheets and commands remain compatible according to the developer. New experimental NOID + QBQ and NOID + Tenrai pairs are not PEPEW dual-mining modes.

Check each developer's release notes for supported hardware, operating systems, fees, and installation requirements. Foztor's Linux builds can also be used through a compatible Windows WSL environment. New releases may supersede the versions listed here.

#### Foztor CPU Miner (Linux / WSL)

```bash
wget https://htn.foztor.net/hoo_cpu-1.5.2.tar.gz -O hoo_cpu-1.5.2.tar.gz && tar -xzf hoo_cpu-1.5.2.tar.gz
cd hoo_cpu
```

#### Foztor NVIDIA GPU Miner (Linux / WSL)

```bash
wget https://htn.foztor.net/hoo_gpu-1.5.2.tar.gz -O hoo_gpu-1.5.2.tar.gz && tar -xzf hoo_gpu-1.5.2.tar.gz
cd hoo_gpu
```

#### FKFC AMD GPU Miner

Download the appropriate package and follow the instructions on the [FKFC Miner release page](https://github.com/hempy420/fkfc-miner-releases/releases/tag/v0.9.7). Use a PEPEPOW-compatible configuration; the Foztor command examples below do not apply to FKFC.

### Optional PEPEPOW + MCA dual mining (Foztor v1.5.2)

The new `--dual-gpu` option in `hoo_gpu` and `hoo_xpu` allows the same supported NVIDIA GPU to mine PEPEPOW (PEPEW) and Mercatura (MCA) concurrently.

- **Supported GPU architectures:** Volta (SM70) and Ampere (SM80/SM86, including RTX 30-series cards). Unsupported GPUs automatically fall back to single-coin HTN/PEPEPOW mining.
- **GPU mode:** `hoo_gpu --dual-gpu` mines PEPEW + MCA when configured for PEPEPOW. Use the supplied `mine_dual_pepew_gpu.sh` sample script.
- **XPU mode:** `hoo_xpu --dual-gpu` mines PEPEW + MCA on supported GPUs while the CPU mines MCA. Use `mine_dual_pepew_xpu.sh`. This is not simultaneous CPU mining of PEPEW.
- **Developer fees:** MCA 1.0% (reduced from 1.5% in v1.5.1); GPU PEPEPOW/HTN 2.0%. The MCA fee reduction does not reduce the PEPEPOW fee.
- **Auto-tuning:** startup calibration selects stable configurations, with GPU tuning results cached for subsequent launches. Use `--reset-autotune` to recalibrate. The new MCA CPU solver and GPU performance improvements are MCA-specific; they are not a measured PEPEW hashrate improvement.

Download and extract the v1.5.2 package, review the PEPEW-specific sample script, and configure your own PEPEW and MCA wallets and pool endpoints before launching it. The option shown above is not a complete command. Single-coin PEPEW mining remains available; dual mining is optional.

Compare PEPEW accepted shares, rejected shares, effective hashrate, power consumption and MCA output against single-coin mining under similar conditions. Dual mining does not guarantee unchanged PEPEW hashrate or higher net rewards. The feature and fee details above are from the developer's release announcement; no independent performance benchmark is claimed here.

### Latest hooXpu updates

The developer has announced Nember support and dual mining with PEPEPOW. Visit the [hooXpu official website](https://hooxpu.foztor.net/) for current packages, supported hardware, configuration and fees, or join the [hooXpu support Discord](https://discord.gg/QSzf35xQb). The v1.5.2 MCA instructions above are historical version-specific examples; do not assume the same flags or hardware requirements apply to Nember.

**Android compatibility:** Foztor's 24 December announcement confirms that [hooDroid](https://hoodroid.htn.foztor.net/) mines HTN only, not PEPEPOW. It is not a PEPEW miner.

### Basic mining flow

1. Create or choose a PEPEPOW wallet.
2. Copy your own PEPEW receiving address.
3. Choose a currently operating PEPEPOW pool and confirm its current Stratum endpoint.
4. Download the recommended miner for your hardware and follow its configuration instructions.
5. Start the miner with your pool URL and wallet address.
6. Confirm accepted shares and check the rejected-share rate on the pool dashboard before leaving the miner unattended. If invalid shares persist after upgrading, verify the pool configuration and report the issue to the miner developer or pool operator.

Example Foztor CPU command:

```bash
./hoo_cpu -o stratum+tcp://YOUR_POOL_HOST:PORT \
  -u YOUR_WALLET_ADDRESS -p x
```

Example Foztor NVIDIA GPU command:

```bash
./hoo_gpu -o stratum+tcp://YOUR_POOL_HOST:PORT \
  -u YOUR_WALLET_ADDRESS -p x --gpu-id 0
```

List available NVIDIA GPUs:

```bash
./hoo_gpu --list-gpu
```

### Mining Pools

Compare pool hashrate, fees, payout rules and block history on [MiningPoolStats — PEPEPOW](https://miningpoolstats.stream/pepepow). The following links are starting points, not a live availability guarantee. Check the selected pool's own connection instructions before mining.

| Pool | Website / reference |
| --- | --- |
| Foztor Community Pool | [community-pool.pepepow.org](https://community-pool.pepepow.org/) |
| PEPEPOW Lab Pool | [pool.pepepow.net](https://pool.pepepow.net/) |
| Zpool | [zpool.ca](https://www.zpool.ca/) |
| BowserLab | [Third-party pool listing](https://www.newblock.app/pools/bowserlab-ddns-net) |

Foztor and Lab Pool publish PEPEPOW-specific connection information. Zpool is a multi-coin pool; confirm its current HooHash PEPEW algorithm and payout currency settings. BowserLab has been reported by third-party trackers, but its direct connection details have not been independently verified here.

Pool availability, hashrate, fees, payout thresholds and Stratum ports may change. Refer to the live directory for additional pools and favor independent pools where practical to help maintain network decentralization. Do not reuse obsolete Memehash or XelisV2 endpoints.

### HiveOS

Use **Custom Miner** with the appropriate Foztor or FKFC package rather than an old Xelis/SRBMiner preset.

Suggested baseline:

| Setting | Value |
| --- | --- |
| NVIDIA / CPU package | Foztor v1.5.2 baseline or current compatible [hooXpu release](https://hooxpu.foztor.net/), or matching ARM64 build |
| AMD package | [FKFC v0.9.7 HiveOS release](https://github.com/hempy420/fkfc-miner-releases/releases/tag/v0.9.7) |
| Installation source | [Foztor downloads](https://htn.foztor.net/) or the FKFC release page |
| Pool URL | current PEPEPOW Stratum URL from the selected pool |
| Wallet | your PEPEW receiving address |
| Password | pool-specific; often `x` |
| `--pepepow` | not required for current Foztor releases with address auto-detection; follow FKFC-specific instructions for AMD |

If HiveOS shows an old Xelis algorithm, unsupported-algorithm message, or rewrites the connection to a legacy WebSocket/Xelis preset, the worker is using the wrong miner configuration.

### Before you start

- Use your own wallet address.
- Verify accepted shares and investigate unusually high rejected or invalid share rates on the pool dashboard.
- Download miner software only from the current source referenced by this guide.
- Re-check pool status before reusing an old flight sheet or command.
- Historical PEPEPOW mining posts may describe Memehash or XelisV2 and must not be used as current HooHash setup instructions.

