# 2026 Laptop Recommendations (v2)

**Scope:** used Lenovo ThinkPad, **AMD only**. Intel configurations are deliberately excluded from this version.
**Purpose:** buy one machine for Python/R development, Debian, and optional light local LLM use.
**Last verified:** 2026-12-11. Supersedes the comparison notes in `2026_laptop_requirements.md`.

## Decision summary

1. Buy a **T14s Gen 3 AMD with 32 GB RAM**; that combination, not the CPU model, is the binding constraint.
2. **Ryzen 7 PRO 6850U** first, **Ryzen 5 PRO 6650U** second. A 6650U with 32 GB beats a 6850U with 16 GB.
3. Reject **8 GB and 16 GB** listings outright: RAM is soldered, no slots, 32 GB is the hard ceiling.
4. Prefer the **400-nit low-power panel** (100 % sRGB) over the 300-nit basic panel.
5. **P14s Gen 3 AMD** is the equally valid fallback — same CPU and RAM platform, cheaper, slightly heavier, no USB4.

## Goal

Purchase a used Lenovo ThinkPad for Python, R, and coding with an optional light local-LLM capability. Debian must install and run normally, and BIOS/firmware must be officially released and straightforward to update.

## Criteria

**What matters**

- AMD processor.
- Debian support, including firmware: the machine runs Debian and its BIOS/firmware can be updated from officially released Lenovo packages through normal tooling.
- Availability on the used market (eBay and similar) at a sane price.
- 32 GB RAM, soldered from the factory is fine.
- 14" display.
- 256 GB or 512 GB SSD.

**What does not matter (deliberately not scored here)**

- Thunderbolt and external GPUs. USB4 on the AMD T14s is a bonus only, not a requirement, and no eGPU is planned.
- RJ45 Ethernet.
- Video-out / TV connection.
- Weight and battery runtime within reason.
- Intel alternatives. Out of scope for v2.

**Nice to have**

- ollama running small models. Useful, not a purchase driver — see the ollama section.

## Current machine as baseline

HP EliteBook 845 G7, AMD Ryzen 7 PRO 4750U, 16 GB, 256 GB.

The 6850U is a modest step up in CPU terms for this workload. The real jumps are the **Radeon 680M** integrated GPU, **LPDDR5-6400** memory, and **USB4** on the T14s. A 32 GB machine is the main reason to upgrade; a 16 GB T14s would largely repeat the current constraint.

## Shortlist: T14s Gen 3 AMD, best to last

| Rank | Configuration | Assessment |
| :-- | :-- | :-- |
| 1 | Ryzen 7 PRO 6850U | 8 cores / 16 threads, Radeon 680M, LPDDR5-6400. Best sustained parallel performance of the AMD options. [^1][^2] |
| 2 | Ryzen 5 PRO 6650U | 6 cores / 12 threads, Radeon 660M, same memory platform. The value pick, and the more common 32 GB configuration on the used market. [^1][^2] |

That is the whole AMD list for this generation. There is no third AMD option in the T14s Gen 3.

## Configuration to buy

- Ryzen 7 PRO 6850U, or Ryzen 5 PRO 6650U if it comes with 32 GB.
- **32 GB RAM** (8 / 16 / 32 GB factory options, soldered, no slots, no upgrade path).
- 1920 × 1200, 400-nit low-power IPS, 100 % sRGB. Measured 379 nits average, 99.8 % sRGB, no PWM.[^1]
- 512 GB SSD. The drive is a standard M.2 2280 PCIe 4.0 part, so capacity can be changed later — RAM cannot.
- Ports as shipped: 1× USB4 40 Gb/s, 1× USB-C 3.2 Gen 2, 2× USB-A 3.2 Gen 1, HDMI, 3.5 mm. No Ethernet.[^1][^2]
- Chassis: about 16.6 mm thick, about 1.22 kg, 57 Wh battery.

The 400-nit panel is worth paying for: Lenovo rates it 100 % sRGB against 45 % NTSC on the basic 300-nit panel.[^2]

## P14s Gen 3 AMD versus T14s Gen 3 AMD

Both use Ryzen PRO 6000 U-series processors, LPDDR5-6400 soldered memory, 32 GB ceiling, no memory slots, and integrated Radeon graphics. Neither has a discrete GPU, and the "workstation" label means application certification, not extra hardware.[^2][^3][^4]

**Advantages of the P14s**

- Usually cheaper for the same CPU and RAM.
- Slightly higher sustained power limit in the thicker chassis. The T14s settles at 24 W sustained; the non-s T14 measured at 25 W and scored marginally higher under sustained multicore load (1766 vs 1686 in Cinebench R15 multi).[^1][^6]
- Standard RJ45 Ethernet and HDMI. Not needed here, but they exist.
- No RAM or performance penalty versus the T14s. Do not treat "P14s" as meaning slower.

**Disadvantages of the P14s**

- Thicker and heavier: 17.9 mm and roughly 1.28–1.4 kg published, against about 16.6 mm and 1.22 kg for the T14s.
- Smaller battery: 39.3 Wh or 52.5 Wh, against 57 Wh. Irrelevant if mostly desk-bound, and used battery condition matters more than nominal capacity anyway.
- **No USB4.** Two USB-C 3.2 Gen 2 ports only. Since USB4 is only a bonus for this purchase, this is a minor loss.

**Verdict.** At the same price and RAM, take the T14s. If the P14s is meaningfully cheaper, or is the one available with 32 GB, take the P14s without hesitation. Check the actual panel on any listing: a P14s can have the basic 300-nit panel.

## Debian support and firmware

The Arch Wiki documentation for the T14s Gen 3 AMD is current and unusually complete (page last edited 2026-05-28), and it supports the reading that this generation is a good Debian machine.[^5]

**Works**

- GPU (amdgpu), Wi-Fi, audio, touchpad, TrackPoint, webcam, fingerprint reader, Bluetooth, smart card.
- WWAN works, but the Quectel EM05-G needs a ModemManager FCC-unlock step; fixed upstream in ModemManager 1.20-1 and later.
- **fwupd / LVFS** covers UEFI BIOS, webcam, touchpad, CPU/GPU, TPM, and the NVMe controller. This is exactly the "officially released, easy firmware update" property required here.
- Use Debian 12 or newer: Rembrandt needs kernel 6.1 or later.

**Firmware points to check before buying**

- **Avoid UEFI 0.1.40** (released 2024-05-05). It breaks suspend, reboot and shutdown, prevents fwupd and TLP services from starting, and hangs `mkinitcpio` autodetect through an `amd_sfh` fault. Newer firmware fixes it.
- **Firmware 0.1.49 and later enables AMD rollback protection** — after that, no BIOS downgrade is possible, even with rollback protection disabled in setup.
- **S3 is not supported.** Only s2idle works. Do not set the BIOS suspend mode to "Linux (S3)"; use the modern s2idle default.
- A BIOS update through fwupd requires "Windows Update UEFI Update" to be enabled in BIOS setup.

None of this requires patched firmware, vendor hacks, or a non-official build. Officially released Lenovo updates applied with fwupd are sufficient, which is the standard this purchase was meant to meet.

## ollama (nice to have)

The 680M is an integrated GPU with no CUDA and no officially supported ROCm target: ROCm does not list the 680M (gfx1035). Practical local inference is therefore CPU or Vulkan-based `llama.cpp`, using shared system RAM, which is another reason 32 GB matters more than the CPU model.

Expect small models to run acceptably and large ones not to. ollama is a bonus here, not a reason to change the machine choice or to pay for a discrete GPU.

## Availability: where and what to search

Used ThinkPad stock and prices move weekly, so no prices are recorded in this document. Check live before buying.

**Places to look, in order**

1. eBay — largest supply of off-lease ThinkPads, and the main market for 32 GB configurations.
2. Lenovo Outlet / Lenovo certified refurbished.
3. Back Market and similar refurbished resellers.
4. Corporate and government surplus sellers, and local recyclers.
5. r/thinkpadsforsale and Facebook Marketplace for cheaper, riskier local deals.

**eBay search strings**

- `ThinkPad T14s Gen 3 6850U 32GB`
- `T14s Gen 3 AMD 32GB`
- `ThinkPad P14s Gen 3 AMD 32GB`
- Add `Ryzen 7 PRO 6850U` or `Ryzen 5 PRO 6650U` to pin the CPU.

**Filters worth setting**

- Condition: Used, or Certified refurbished.
- RAM: 32 GB.
- Seller accepts returns; avoid "no returns" on a used laptop.
- Domestic shipping, so a return is practical.

**What is actually scarce**

- 6850U **plus** 32 GB **plus** the 400-nit panel is the rare combination. Expect to wait or to compromise.
- 6650U with 32 GB is common enough and is the pragmatic purchase.
- 16 GB units are plentiful and cheap. They are not a bargain; they are a dead end.

**Price sanity check.** Compare each listing against the median of the same CPU and RAM combination, not against the model name. A 16 GB machine at a low price is still the wrong machine.

## Listing record

Fill one row per candidate as you find it, so listings can be compared and re-checked.

| Date seen | Model | Machine type | CPU | RAM | Panel | Battery health / cycles | BIOS version | Price | Seller / warranty | URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
|  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |

## Buyer's checklist

- [ ] Machine type matches the model: T14s Gen 3 AMD is 21CQ / 21CR; P14s Gen 3 AMD is 21J5 / 21J6. Confirm against the Lenovo PSREF sheet for the exact model before paying.
- [ ] 32 GB confirmed from the listing, the BIOS screen, or `sudo dmidecode -t memory`.
- [ ] Panel confirmed as 1920 × 1200 and, ideally, the 400-nit version.
- [ ] Battery health and cycle count requested from the seller.
- [ ] BIOS version reported, to avoid 0.1.40 and to know whether rollback protection is already active.
- [ ] BIOS is not password-locked, and Computrace / Absolute is not enabled.
- [ ] `fwupdmgr get-devices` output requested from the seller if the machine already runs Linux.
- [ ] SSD is a standard M.2 2280 drive, not an odd small-form-factor part.
- [ ] Return window and warranty in writing.

## Notes on sourcing

Specifications and benchmarks above come from Notebookcheck reviews of the specific models listed, Lenovo PSREF datasheets, and the Arch Wiki. Benchmarks are from the era of release, not retested today. Linux and firmware details were current as of 2026-12-11 and should be re-checked against the Arch Wiki page before purchase.

[^1]: https://www.notebookcheck.net/Lenovo-ThinkPad-T14s-G3-AMD-laptop-review-Quiet-and-efficient-workhorse-with-Ryzen-power.682906.0.html

[^2]: https://psref.lenovo.com/syspool/Sys/PDF/ThinkPad/ThinkPad_T14s_Gen_3_AMD/ThinkPad_T14s_Gen_3_AMD_Spec.pdf

[^3]: https://www.notebookcheck.net/Lenovo-ThinkPad-P14s-G3-AMD-21J6S05000.1069184.0.html

[^4]: https://psref.lenovo.com/syspool/Sys/PDF/ThinkPad/ThinkPad_P14s_Gen_3_AMD/ThinkPad_P14s_Gen_3_AMD_Spec.pdf

[^5]: https://wiki.archlinux.org/title/Lenovo_ThinkPad_T14s_(AMD)_Gen_3

[^6]: https://www.notebookcheck.net/Lenovo-ThinkPad-T14-G3-AMD-laptop-review-Ryzen-7-6850U-without-USB4.676899.0.html
