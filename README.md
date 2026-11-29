**English** | [Türkçe](README.tr.md)

<p align="center">
  <img src="docs/assets/banner.png" alt="nopCommerce plugin: learning plugin development on the nopCommerce source." width="100%">
</p>

<p align="center">
  <img alt="Learning archive" src="https://img.shields.io/badge/status-learning%20archive-2f5bd3?labelColor=1f2937">
  <img alt="nopCommerce 4.50" src="https://img.shields.io/badge/nopCommerce-4.50-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/year-2022-2f5bd3?labelColor=1f2937">
</p>

# nopCommerce plugin

> **Learning archive.** I wrote this while learning, in 2022. It is kept as a record and is read-only: not maintained and not meant for production use.

The nopCommerce 4.50 source (.NET 6), used in August 2022 to learn how its plugin system works. Almost everything here is nopCommerce's own code; my part is two plugins in the `Kuantum Plugins` group.

## What's inside

| Path | What it is |
|---|---|
| `CustomPlugins/Kuantum.Plugin.Demo.FirstPlugin` | A minimal first plugin |
| `Plugins/Kuantum.Plugin.Widgets.SwiperSlider` | A slider widget built on Swiper.js, with its own settings, data, admin views and notes |
| everything else | nopCommerce 4.50 itself (`Libraries`, `Presentation`, `Plugins/Nop.*`, `Tests`, `Build`) |

nopCommerce is distributed under the [nopCommerce Public License 3.0](LICENSE.md).

## Running it

Open `NopCommerce.sln` with the .NET 6 SDK and run `Presentation/Nop.Web`; the installer asks for a database.

## Where my work is now

This repository is a snapshot of how I learned, not how I build today. For current work see [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) and [cahitarslan.com](https://cahitarslan.com).
