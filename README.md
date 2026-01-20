# ⚡ MarketPulse: E-commerce Intelligence Platform

![Version](https://img.shields.io/badge/version-1.2.0-blue?style=flat-square)
![Status](https://img.shields.io/badge/status-production-success?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.95-009688?style=flat-square&logo=fastapi&logoColor=white)
![Postgres](https://img.shields.io/badge/PostgreSQL-15.0-4169E1?style=flat-square&logo=postgresql&logoColor=white)

> **⚠️ Disclaimer:** Исходный код ядра системы находится в закрытом корпоративном GitLab **МГТУ им. Н.Э. Баумана**. Данный репозиторий служит демонстрацией архитектурных решений, интерфейса и функциональности (Showcase).

---

## 🚀 О проекте

**MarketPulse** — это высоконагруженная аналитическая система для селлеров Ozon и Wildberries. Она решает проблему "слепого" ценообразования, отслеживая демпинг конкурентов в реальном времени и автоматически предлагая оптимальные стратегии (Dynamic Pricing).

**Ключевые показатели:**
*   🚀 **Performance:** Обработка 5,000+ SKU за цикл (15 минут).
*   ⏱ **Latency:** Уведомление о демпинге приходит через 30-60 секунд после изменения цены на маркетплейсе.
*   📉 **Impact:** Сокращение времени на ручной мониторинг на 100%.

---

## 📸 Интерфейс системы

### 1. Центр управления (Dashboard)
Единый пульт управления мониторингом. Отображает Price Index, здоровье парсеров и ленту последних изменений.
![Web Dashboard](dashboard.png)

### 2. Детальная аналитика (Product Drill-down)
Глубокое погружение в метрики конкретного SKU. График подсвечивает моменты демпинга и сопоставляет их с действиями конкурентов.
![Product Analytics](analytics.png)

### 3. Мобильный ассистент (Telegram Bot)
Бот позволяет реагировать на инциденты на ходу. Реализованы Rich-уведомления с кнопками действий (Actionable Notifications).
<p align="center">
  <img src="mobile_bot.png" width="800" alt="Mobile Bot Interface">
</p>

---

## 🏗 Архитектура (System Design)

Система построена на микросервисной архитектуре с использованием асинхронного взаимодействия.

![System Architecture](architecture.png)

### Компоненты системы:

| Сервис | Технологии | Роль в системе |
|:---|:---|:---|
| **Parser Core** | `Python`, `aiohttp`, `Tenacity` | Асинхронный сбор данных с ротацией прокси. Устойчив к блокировкам (Anti-Detect). |
| **API Gateway** | `FastAPI` | Единая точка входа для фронтенда и внешних интеграций. |
| **Task Queue** | `Celery`, `Redis` | Распределение нагрузки. Гарантирует, что данные не потеряются при пиках трафика. |
| **Data Layer** | `PostgreSQL`, `SQLAlchemy 2.0` | Хранение истории цен (Time-series подход к данным). |
| **Bot Service** | `Aiogram 3.x` | Event-driven сервис уведомлений. Подписан на события изменения цен. |

---
