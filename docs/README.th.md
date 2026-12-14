<div align="center">

# VortexEx Gen-3 — แพลตฟอร์มเทรดสินทรัพย์หลากหลายระดับโลกและโครงสร้างพื้นฐานแบบโมดูลาร์

**6 ตลาดหลักโลก (หุ้นสหรัฐฯ / ฮ่องกง / อังกฤษและยุโรป สินค้าโภคภัณฑ์และดัชนี Forex + ปุ่มเปิด/ปิด Crypto ในคลิกเดียว) · เพิ่มสินทรัพย์กำหนดเองฟรีไม่จำกัด · ฟีดราคาสดไม่ต้องใส่ API Key · Node.js 20 + Go Sidecar + บัญชี PostgreSQL `NUMERIC(32,8)` ACID · ติดตั้ง Docker ใน 5 นาที**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [Português](README.pt.md) · [ภาษาไทย](README.th.md)

[![แซนด์บ็อกซ์ฟรี](https://img.shields.io/badge/แซนด์บ็อกซ์ฟรี-หลายสินทรัพย์-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![หน้าร้านอย่างเป็นทางการ](https://img.shields.io/badge/ติดตั้งใน_5_นาที-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![พันธมิตรและตัวแทน](https://img.shields.io/badge/พันธมิตร-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## แซนด์บ็อกซ์สองหน้าจอออนไลน์ฟรี (`$0` — ไม่ต้องสมัครสมาชิก)

- **แซนด์บ็อกซ์หลายสินทรัพย์แบบอินเทอร์แอกทีฟ (`$0`)**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **วิดีโอสาธิต 1080p**: [EN](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4) · [ZH](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **ออกใบอนุญาตอัตโนมัติ**: [https://vortexex.cymru](https://vortexex.cymru) · **Telegram**: [@ANTolllo](https://t.me/ANTolllo)

---

## 6 กลุ่มสินทรัพย์ระดับโลก & เพิ่มสินทรัพย์กำหนดเองฟรีไม่อั้น

| กลุ่มสินทรัพย์ | สัญลักษณ์มาตรฐานในตัว | ระบบเวลาเปิด-ปิดตลาด DST และวันหยุด | ค่าเริ่มต้นโรงงาน |
| :--- | :--- | :--- | :--- |
| **US Equities (หน้าแรกเริ่มต้น)** | หุ้นสหรัฐฯ และ ETF 20+ รายการ (`AAPL`, `NVDA`, `TSLA`, `MSFT`, `SPY`, `QQQ`) | `America/New_York` DST (`PRE_MARKET`, `REGULAR`, `AFTER_HOURS`, `CLOSED`) | **เปิด (หน้าแรก)** |
| **HK Equities** | หุ้นฮ่องกง HKEX 12 รายการ (`0700.HK`, `9988.HK`, `3690.HK`, `1810.HK`) | `Asia/Hong_Kong` + **บล็อกช่วงพักเที่ยง 12:00–13:00** | **เปิด** |
| **UK / EU Equities** | `SHEL.L` (แปลงหน่วย GBp→GBP อัตโนมัติ), `HSBA.L`, `AZN.L`, `ASML.AS`, `LVMH.PA`, `SAP.DE` | `Europe/London` และ `Europe/Berlin` DST | **เปิด** |
| **Commodities & Indices** | `XAU/USD`, `XAG/USD`, `WTI`, `SPX500`, `NAS100`, `HSI`, `UK100` | เปิดทำการ **24/5** + ปิดอัตโนมัติสุดสัปดาห์ | **เปิด** |
| **Forex Majors** | `EUR/USD`, `GBP/USD`, `USD/JPY`, `AUD/USD`, `USD/CAD`, `USD/CHF` | ตลาดแลกเปลี่ยนสากล **24/5** | **เปิด** |
| **Crypto (โมดูลทางเลือก)** | คู่เทรดสปอต/เพอร์เพชวล 70+ รายการ | 24/7 | **สวิตช์ 1 คลิกในแอดมิน** *(ซ่อนเริ่มต้น)* |
| **Custom Instruments** | **ฟรีไม่จำกัดในเวอร์ชัน Base** — กำหนดสัญลักษณ์ สกุลเงินอ้างอิง และฟีดเองได้ | ตารางตลาด เวลาเฉพาะ หรือ `SIMULATION_24X7` | **ฟรีทุกแพ็กเกจ** |

- **ระบบเชื่อมต่อข้อมูล 2 ชั้น**: แสดงกราฟและราคาจริงภายใน 5 นาที **โดยไม่ต้องใช้ API Key (Tier-1)** พร้อมสลับใช้ **Twelve Data / Finnhub / Polygon.io** ได้ทันทีจากหน้าจัดการ
- **สถาปัตยกรรมแบบโมดูล (`1 Base + 6 DLC`)**: Open-UI 10 ภาษา แยกสิทธิ์ 4 บทบาท (`SUPER_ROOT`, `SITE_OPERATOR`, `affiliate`, `user`) รองรับ `xpub` (ไม่เก็บ Private Key บน VPS) Go Sidecar + PostgreSQL ACID แพ็กเกจรายเดือน `$399 / $699 / $999` (โปรเดือนแรก `$99`) หรือซื้อขาด V1 `$2,800`–`$8,100`
