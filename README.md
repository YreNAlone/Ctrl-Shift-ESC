# SI-CTRL+ESC

**Electronic Speed Controller Komutasi Trapezoidal dengan Proteksi Arus dan Suhu Berbasis Penurunan Daya Bertahap untuk Aplikasi UAV Fixed-Wing**

[![Capstone Design](https://img.shields.io/badge/Capstone%20Design-Embedded%20%26%20Power%20Electronics-blue.svg)](#)
[![KiCad](https://img.shields.io/badge/EDA-KiCad%2010.0-314CB0.svg)](PCB/)
[![PCB](https://img.shields.io/badge/PCB-4--Layer%20FR4-2EA44F.svg)](PCB/)
[![MCU](https://img.shields.io/badge/MCU-STM32F051C8T6-03234B.svg)](datasheets/STM32F051C8T6.pdf)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

---

## Project Overview & Motivation

Modul Electronic Speed Controller (ESC) komersial pada UAV *fixed-wing* (termasuk untuk riset aeromodelling dan kompetisi robot terbang) sering mengalami kegagalan propulsi fatal di udara akibat praktik *over-volting* baterai LiPo oleh operator. Kenaikan tegangan memaksa motor BLDC berputar lebih cepat sementara beban torsi aerodinamis baling-baling meningkat secara kuadratik terhadap kecepatan putar, sehingga arus melonjak drastis dan memicu *thermal runaway* pada MOSFET.

Berbeda dari ESC konvensional yang memakai proteksi *hard cut-off* (mematikan motor seketika dan berisiko membuat pesawat *crash*), **SI-CTRL+ESC** mengintegrasikan sensor arus dan suhu *built-in* dengan algoritma **penurunan daya bertahap (*power derating*)** berbasis firmware. Saat arus atau suhu mendekati batas kritis, mikrokontroler menurunkan *duty cycle* PWM secara proporsional untuk menjaga MOSFET tetap aman sambil mempertahankan sisa daya dorong (*thrust*) agar operator tetap dapat melakukan manuver atau pendaratan darurat.

---

## Key Specifications

| Kategori | Parameter | Spesifikasi |
| :--- | :--- | :--- |
| **Umum** | Tipe Kontrol | ESC 3-fasa, *sensorless* (Back-EMF), komutasi trapezoidal 6-langkah |
| | Dimensi & Layer PCB | 4-layer FR4, `99,8 × 82,5 mm`, ketebalan `±1,6 mm` |
| **Daya** | Baterai (LiPo) | 4S–6S (`14–25,2 V` DC; min. `±13,7 V`, batas komponen `40 V`) |
| | Arus Kontinu | `±50–65 A` tanpa heatsink (`100 A` kontinu membutuhkan $R_{\theta(j-a)} \lesssim 10\text{ }^\circ\text{C/W}$ per FET) |
| | Arus Puncak Desain | `100 A` |
| | MOSFET Daya | `6 × SE40150` (`40 V`, $R_{DS(on)}$ `1,9 mΩ` typ / `2,4 mΩ` max @ `10 V`; jalur 2 FET seri `3,8 mΩ` typ @ `25 °C`) |
| **Kontrol** | Mikrokontroler | `STM32F051C8T6` (ARM Cortex-M0 `48 MHz`, `64 KB` Flash, LQFP-48) |
| | Frekuensi & Resolusi PWM | `24 kHz` rekomendasi (`48 kHz` maks. praktis), `2000` langkah (`±11-bit`) |
| | *Dead-Time* | `≥ 1,5 µs` (periferal `TIM1`) |
| | Kecepatan Elektrik Maks. | `±144.000 eRPM` @ `24 kHz` |
| | Sinyal Input & Gate Driver | 1 jalur (`PB4` / `TIM3_CH1`); Gate Driver `FD6288T` (`1,5 A / 1,8 A` peak) |
| **Sensor & Telemetri** | Sensor Arus | `0–131 A` searah, resolusi `32 mA/LSB` (ADC 12-bit), bandwidth `15,9 kHz`, akurasi `±1,4 A` (RSS) s.d. `±2,4 A` @ `100 A` |
| | Tegangan & Back-EMF | `0–36,3 V` (`8,9 mV/LSB`); 3-fasa BEMF + titik netral virtual (pembagi `1/11`) |
| | Sensor Suhu | Termistor NTC `MF52 10K` di area MOSFET |
| **Catu Internal** | Rail Tegangan & Proteksi | Rail logika `3,31 V` & rail gate `11,84 V`; UVLO driver, OCP hiccup & *thermal shutdown* `TPS5430DDAR` |

---

## System Architecture

1. **Power Supply & DC-Link:** Tegangan baterai LiPo 4S–6S disaring oleh 5 kapasitor elektrolit *low-ESR* (`220 µF 100 V`, total `1100 µF`) dan diturunkan oleh dua regulator buck `TPS5430DDAR` menjadi rail gate `11,84 V` dan rail logika `3,31 V`.
2. **3-Phase Inverter & Gate Driver:** `STM32F051C8T6` menerima sinyal throttle pada `PB4` (`TIM3_CH1`) dan membangkitkan 6 sinyal PWM komplementer (`TIM1`) dengan *dead-time* `≥ 1,5 µs`, diperkuat oleh gate driver `FD6288T` untuk menggerakkan 6 MOSFET `SE40150`.
3. **Sensorless Back-EMF Detection:** Deteksi *zero-crossing* pada fasa mengambang dilakukan menggunakan jaringan pembagi tegangan `1/11` terhadap titik netral virtual untuk menyinkronkan urutan komutasi 6-langkah.
4. **Current & Thermal Sensing:** Arus *low-side* diukur menggunakan 2 resistor shunt `1 mΩ` paralel (`0,5 mΩ`, `6 W`) dan penguat `INA180A2IDBVR` (sampling ADC tersinkronisasi PWM), sedangkan suhu PCB di sekitar MOSFET dibaca melalui termistor NTC `MF52 10K`.
5. **Power Derating Flow:** Saat pembacaan arus atau suhu melewati ambang aman, firmware menurunkan batas maksimum *duty cycle* PWM secara bertahap dan proporsional tanpa mematikan motor. Pemutusan darurat via *break input* `TIM1` hanya aktif pada kondisi bahaya ekstrem/hubung singkat, dan batas *duty cycle* dipulihkan bertahap setelah parameter kembali di bawah ambang histeresis.

---

## Hardware & Component Datasheets

| Komponen | Fungsi Utama | Qty | Datasheet |
| :--- | :--- | :---: | :--- |
| **STM32F051C8T6** | Mikrokontroler utama (Cortex-M0 48 MHz, TIM1 PWM, ADC 12-bit) | 1 | [STM32F051C8T6.pdf](datasheets/STM32F051C8T6.pdf) |
| **SE40150** | MOSFET daya 3-phase inverter (`40 V`, `1,9 mΩ` typ) | 6 | [SE40150.pdf](datasheets/SE40150.pdf) |
| **FD6288T** | Gate driver 3-fasa dengan UVLO & arus puncak `1,5 A / 1,8 A` | 1 | [FD6288T.pdf](datasheets/FD6288T.pdf) |
| **TPS5430DDAR** | Regulator buck step-down untuk rail `11,84 V` & `3,31 V` | 2 | [TPS5430.pdf](datasheets/TPS5430.pdf) |
| **INA180A2IDBVR / INA2180** | Current-sense amplifier *low-side* | 1 | [INA2180.pdf](datasheets/INA2180.pdf) |
| **B320 / B350A-13** | Dioda Schottky untuk *catch diode* buck & bootstrap gate driver | 5 | [B320.pdf](datasheets/B320.pdf) |

---

## Repository Structure

```text
Ctrl-Shift-ESC/
├── PCB/                  # File skematik, layout PCB 4-layer, dan project KiCad
│   ├── SI-CTRL-ESC.kicad_pcb
│   ├── SI-CTRL-ESC.kicad_pro
│   └── SI-CTRL-ESC.kicad_sch
├── datasheets/           # Kumpulan datasheet PDF komponen utama
│   ├── B320.pdf
│   ├── FD6288T.pdf
│   ├── INA2180.pdf
│   ├── SE40150.pdf
│   ├── STM32F051C8T6.pdf
│   └── TPS5430.pdf
├── images/               # Dokumentasi visual & ekspor skematik
│   └── Skematik.jpg
├── .gitignore            # Pengecualian file sementara KiCad, IDE, LTspice, & OS
└── README.md             # Dokumentasi proyek
```

---

## Schematic

![SI-CTRL+ESC Schematic](images/Skematik.jpg)
