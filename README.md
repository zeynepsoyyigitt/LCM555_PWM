# LMC555 RC PWM Darbe Üreteci

LMC555 zamanlayıcı entegresi ile yapılmış, basit ve ucuz bir RC PWM darbe üreteci. Proje KiCad ile tasarlanmıştır.

**Hazırlayanlar:** Zeynep Naz Soyyiğit, Sümeyye Kurt

## Devre

- **U1:** LMC555 (CMOS 555 zamanlayıcı)
- **RV1:** 100k potansiyometre (darbe genişliği ayarı)
- **R2:** 100k, **R3:** 1.8M, **R4:** 5.1k
- **C1:** 9n, **C2 / C4:** 10n, **C3:** 10µ (elektrolitik)
- **D1:** 1N4148, **Z1:** 4.7V zener
- **J1:** Besleme girişi (vida klemens), **J2:** TTL çıkış (3 pinli konnektör)
- Besleme: 5 V

Şemada `.tran 10u 100m` geçici analiz simülasyonu ayarlıdır (KiCad içindeki SPICE simülatörü).

## Dosyalar

| Dosya / Klasör | Açıklama |
|---|---|
| `LCM555_PWM.kicad_pro` | KiCad proje dosyası (bunu açın) |
| `LCM555_PWM.kicad_sch` | Devre şeması |
| `LCM555_PWM.kicad_pcb` | Baskı devre (PCB) tasarımı |
| `LCM555_PWM.wbk` | Simülasyon ayarları |
| `TLC555_kicad.lib` | 555 SPICE modeli |
| `gerber/` | PCB üretim dosyaları (Gerber + delik dosyaları) |
| `LCM555_PWM-B_Cu.gbr_iso_combined_cnc.nc` | CNC ile PCB kazıma için G-code |
| `LCM555_PWM/` | Şema, PCB ve simülasyon ekran görüntüleri |

## Açmak için

[KiCad](https://www.kicad.org/) programını kurun ve `LCM555_PWM.kicad_pro` dosyasını açın.
