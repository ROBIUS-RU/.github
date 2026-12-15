<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ROBIUS-RU/.github/main/profile/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/ROBIUS-RU/.github/main/profile/banner-light.svg" alt="ROBIUS IT — инфраструктура, продукты, open source" width="100%">
  </picture>
</div>

<div align="center">

[![Сайт](https://img.shields.io/badge/robius.ru-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://robius.ru)
[![Почта](https://img.shields.io/badge/mail@robius.ru-0f172a?style=flat-square&logo=maildotru&logoColor=white)](mailto:mail@robius.ru)
![Локация](https://img.shields.io/badge/%D0%A0%D0%BE%D1%81%D1%81%D0%B8%D1%8F-0f172a?style=flat-square&logo=googlemaps&logoColor=white)
[![Open Source](https://img.shields.io/badge/open%20source-lostfound-0f172a?style=flat-square&logo=github&logoColor=white)](https://github.com/ROBIUS-RU/lostfound)
[![Demo](https://img.shields.io/badge/demo-poterya.duckdns.org-0f766e?style=flat-square&logo=googlechrome&logoColor=white)](https://poterya.duckdns.org)

</div>

**ROBIUS IT** — инженерная лаборатория полного цикла: проектируем, строим и эксплуатируем private cloud, self-hosted сервисы и продукты — от сети и железа до интерфейсов и AI-агентов.

## Чем занимаемся

| Направление | Что делаем |
| :--- | :--- |
| **🏗️ Инфраструктура** | Edge и TLS, VPN, k3s, виртуализация, хранение, мониторинг и резервные копии. Всё как код — с проверкой восстановления. |
| **🧩 Продукты** | Стриминговый движок, VPN-платформа, веб-сервисы и внутренние инструменты, которые мы сами используем каждый день. |
| **🔐 Безопасность** | FreeIPA и LDAP, TOTP, минимальные привилегии, раздельные учётки и плановая ротация секретов. |
| **🤖 AI и автоматизация** | Локальные LLM, агенты, MCP-инструменты и автоматизация рутины без внешних SaaS. |

## Как это устроено

```mermaid
flowchart LR
    I([Интернет]) --> E["Edge<br/>TLS · reverse proxy"]
    E --> S["Сервисы<br/>web · mail · git · media"]
    S --> P["Private cloud<br/>k3s · VM · storage"]
    P --> M["Наблюдаемость<br/>метрики · логи · алерты"]
    P --> B["Бэкапы<br/>offsite · проверка"]
```

## Проекты

| Проект | Что это | Стек |
| :--- | :--- | :--- |
| **[lostfound](https://github.com/ROBIUS-RU/lostfound)** · [demo](https://poterya.duckdns.org)<br><sub>публичный</sub> | Бюро находок вуза: анонимные чаты, токены только в браузере, self-hosted | JavaScript |
| **kino** | Движок стриминга для Stremio: полноценный libtorrent и HLS-транскод в одном контейнере | Python · Docker · NVENC |
| **vpn-core** | Ядро VPN-пула: проверка узлов L0–L5, score и экспорт подписок | Python · Flask |
| **HPI** | Платформа оценки человеческого потенциала: диагностика, Pro-опросы, личный кабинет | React · TypeScript |
| **Infra as Code** | Ansible, Caddy, FreeIPA, k3s, мониторинг и бэкапы лаборатории | Ansible · Linux |

<sub>Публичный проект — только `lostfound`; остальные репозитории внутренние и доступны участникам организации.</sub>

## Стек

<div align="center">

![Linux](https://img.shields.io/badge/Linux-0f172a?style=flat-square&logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0f172a?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/k3s-0f172a?style=flat-square&logo=kubernetes&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-0f172a?style=flat-square&logo=ansible&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-0f172a?style=flat-square&logo=caddy&logoColor=white)
![Python](https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-0f172a?style=flat-square&logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f172a?style=flat-square&logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-0f172a?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-0f172a?style=flat-square&logo=grafana&logoColor=white)

</div>

## Принципы

- **Self-hosted first.** Данные и сервисы живут на нашей инфраструктуре; внешние зависимости — осознанное решение, а не по умолчанию.
- **Всё как код.** Конфиги, плейбуки и пайплайны в Git. Ручной шаг допустим только там, где иначе нельзя.
- **Проверяем, а не верим.** У каждого «работает» есть команда, лог, метрика или отчёт о восстановлении.
- **Минимум привилегий.** Отдельные учётки, TOTP, короткоживущие доступы и плановая ротация секретов.

## Связаться

- 🌐 Сайт: [robius.ru](https://robius.ru)
- ✉️ Почта: [mail@robius.ru](mailto:mail@robius.ru)
- 🔐 Политика безопасности: [SECURITY.md](https://github.com/ROBIUS-RU/.github/blob/main/SECURITY.md)
- 🐙 Публичные репозитории и issue: [github.com/ROBIUS-RU](https://github.com/ROBIUS-RU)

> По вопросам безопасности пишите на почту — пожалуйста, не открывайте публичный issue.

<div align="center"><sub>© 2026 ROBIUS IT · собрано и проверено в лаборатории</sub></div>
