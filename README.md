# android_kernel_xiaomi_renoir-devicetrees

Device tree sources for the **Xiaomi Mi 11 Lite 5G** (`renoir`, Snapdragon 780G, SM7350).

Supports **Linux 5.15 GKI (Android 17)** and **Linux 6.12 LTS**.

## Features & Highlights
* **MicroSD Storage Fix:** Native continuous power hold (`broken-cd`) with explicit `mmc1 = &sdhc_2` binding, verified on 512 GB exFAT cards.
* **AMOLED Display:** Full Samsung K9 90Hz and 60Hz DSI command-mode profiles with calibrated punch-hole cutouts and high brightness mode (HBM).
* **Dual Stereo Audio:** Cirrus Logic dual smart amplifiers routed over Qualcomm LPASS SLIMbus with Dolby Atmos spatial rendering.
* **Touch:** Native FocalTech and Goodix dual-panel TLMM interrupt routing with double-tap-to-wake (`DT2W`).

## Credits & Attribution
* **[ianchb](https://github.com/ianchb)**: Original Renoir Linux 5.15 device tree bringup, display clock bindings, and audio SLIMbus definitions.
* **[Failedmush](https://github.com/Failedmush1)**: MicroSD card hardware fix (`mmc1` alias, PMIC L9C/L6C voltage rails, active-low GPIO continuous power hold), exFAT FUSE recovery integration, and 6.12 forward-porting.
* **The LineageOS Project & Qualcomm**: Hardware definitions and SoC platform references.
