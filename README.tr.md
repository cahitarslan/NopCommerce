[English](README.md) | **Türkçe**

<p align="center">
  <img src="docs/assets/banner.tr.png" alt="nopCommerce eklentisi: nopCommerce kaynak kodu üzerinde eklenti geliştirmeyi öğrenmek." width="100%">
</p>

<p align="center">
  <img alt="Öğrenme arşivi" src="https://img.shields.io/badge/durum-%C3%B6%C4%9Frenme%20ar%C5%9Fivi-2f5bd3?labelColor=1f2937">
  <img alt="nopCommerce 4.50" src="https://img.shields.io/badge/nopCommerce-4.50-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/y%C4%B1l-2022-2f5bd3?labelColor=1f2937">
</p>

# nopCommerce eklentisi

> **Öğrenme arşivi.** Bunu 2022 yılında öğrenirken yazdım. Kayıt olarak duruyor ve salt okunur: bakımı yapılmıyor, üretimde kullanmak için değil.

Ağustos 2022'de eklenti sistemini öğrenmek için kullandığım nopCommerce 4.50 kaynak kodu (.NET 6). Buradaki kodun neredeyse tamamı nopCommerce'in kendisine ait; benim kısmım `Kuantum Plugins` grubundaki iki eklenti.

## İçinde ne var

| Yol | Ne |
|---|---|
| `CustomPlugins/Kuantum.Plugin.Demo.FirstPlugin` | En küçük ilk eklenti |
| `Plugins/Kuantum.Plugin.Widgets.SwiperSlider` | Swiper.js üzerine kurulu, kendi ayarı, verisi, yönetim ekranları ve notları olan slider widget'ı |
| geri kalanı | nopCommerce 4.50'nin kendisi (`Libraries`, `Presentation`, `Plugins/Nop.*`, `Tests`, `Build`) |

nopCommerce, [nopCommerce Public License 3.0](LICENSE.md) ile dağıtılıyor.

## Çalıştırmak

`NopCommerce.sln` dosyasını .NET 6 SDK ile açıp `Presentation/Nop.Web` projesini çalıştır; kurulum ekranı bir veritabanı istiyor.

## Bugünkü işlerim

Bu repo nasıl öğrendiğimin bir kaydı, bugün nasıl yazdığımın değil. Güncel işler için [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) ve [cahitarslan.com](https://cahitarslan.com).
