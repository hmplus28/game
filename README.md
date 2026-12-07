# Ludo Arena — Multiplayer RTL Persian Ludo | منچ رقابتی آنلاین

> A competitive, mobile-friendly **RTL Persian Ludo (منچ)** web game built with **React**, **TypeScript**, and **Tailwind CSS**, paired with a **Django REST API** backend for dice rolls, move validation, and game room state.

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)]()
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)]()
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)]()
[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)]()

---

## English Overview

**Ludo Arena** brings the classic Ludo board game to the web with full right-to-left (RTL) Persian UI polish, responsive board rendering, and modular client/server architecture.

### Architecture & Features
| Layer | Stack | Responsibilities |
|-------|-------|------------------|
| **Frontend (`client/`)** | React, TypeScript, Tailwind CSS | Interactive RTL Ludo board, animations, dice UI, room lobby |
| **Backend (`django_backend/`)** | Python, Django, DRF | Dice roll endpoints, move validation, room & turn state |
| **Shared (`shared/`)** | TypeScript | Shared game types and board constants |

### Quick Start
```bash
git clone https://github.com/hmplus28/game.git
cd game
pnpm install
pnpm dev
```

---

## معرفی فارسی — بازی منچ رقابتی Ludo Arena

**Ludo Arena** یک تجربه مدرن و رقابتی از بازی کلاسیک **منچ** با رابط کاربری کاملاً فارسی و راست‌به‌چپ (RTL) است. فرانت‌اند با **React + TypeScript + Tailwind CSS** و سرویس بک‌اند آن با **Django** پیاده‌سازی شده است.

### امکانات و ساختار پروژه
- **تخته تعاملی و انیمیشن‌های روان:** رابط کاربری واکنش‌گرا و مناسب موبایل و دسکتاپ.
- **سرویس بک‌اند Django:** مدیریت اتاق‌های بازی، پرتاب تاس، ثبت حرکت‌ها و وضعیت نوبت بازیکنان.
- **تایپ‌اسکریپت یکپارچه:** اشتراک‌گذاری مدل‌ها و قوانین بازی بین کلاینت و سرور.

---

**Author / توسعه‌دهنده:** [Hamidreza Mehrabadi](https://hamidrezamehrabadi.ir/)
