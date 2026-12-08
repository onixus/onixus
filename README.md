<div align="center">

# onixus

### Открытые системы безопасности, которыми можно пользоваться без словаря

Я собираю отдельные программы в одну линейку: найти, что торчит наружу, проверить починку, не пустить опасный запуск и убедиться, что защита это замечает.

[![Витрина](https://img.shields.io/badge/витрина%20с%20схемами-onixus.github.io-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://onixus.github.io)
[![GitHub](https://img.shields.io/badge/код-github.com%2Fonixus-181717?style=for-the-badge&logo=github)](https://github.com/onixus?tab=repositories)

<sub>English: open security systems with clear boundaries. Each tool does one job and can be read on its own.</sub>

</div>

---

## С чего начать

| Если вы… | Откройте |
| --- | --- |
| хотите понять за минуту, чем я занимаюсь | останьтесь на этой странице |
| хотите схемы и роли «инженер / руководитель» | [onixus.github.io](https://onixus.github.io) |
| ищете, что поставить у себя для поиска уязвимостей | [Shapoclyack](https://github.com/onixus/Shapoclyack) |
| ищете свой VPN-клиент | [R-TrustTunnel](https://github.com/onixus/Rust-trustvpn) |

Это не магазин и не одна большая программа. Это набор открытых репозиториев. Часть общей платформы (шлюз и внутренние сервисы) в публичный GitHub не выкладывается.

Сканировать и проверять можно только свои системы или те, на которые есть разрешение.

---

## Что это даёт обычному человеку

Не названия технологий, а задачи.

| Задача | Проект | Одной фразой |
| --- | --- | --- |
| Увидеть, какие сервисы компании видны из интернета, и не закрывать заявку, пока проверка не подтвердит починку | [Shapoclyack](https://github.com/onixus/Shapoclyack) | учёт уязвимостей, который не верит галочке в тикете |
| Узнать, что установлено на компьютерах, не превращая их в тестовый стенд | [Lariska](https://github.com/onixus/Lariska) | тихий агент инвентаризации |
| Решать, какие сайты можно открывать, и кэшировать остальное | [BSDM-Proxy](https://github.com/onixus/bsdm-proxy) | быстрый веб-шлюз |
| Не дать опасному контейнеру запуститься и остановить его, если он уже работает | [Ferrum](https://github.com/onixus/Ferrum) | контроль Kubernetes |
| Проверить, замечает ли защита учебную атаку, не ломая боевые данные | [Asmodeus](https://github.com/onixus/Asmodeus) | безопасные учения для защиты |
| Подключиться к своему VPN с компьютера или телефона | [R-TrustTunnel](https://github.com/onixus/Rust-trustvpn) | свой клиент, не обёртка над чужим |
| Поднять сервер для этого клиента | [tunnel](https://github.com/onixus/tunnel) | портал и установщики сервера |

```mermaid
flowchart LR
    A["Компьютеры<br/>Lariska"] --> S["Учёт уязвимостей<br/>Shapoclyack"]
    N["Что видно из интернета"] --> S
    K["Контейнеры<br/>Ferrum"] --> S
    W["Сайты<br/>BSDM-Proxy"] --> S
    T["Учебная атака<br/>Asmodeus"] --> K
    T --> W
    C["VPN-клиент<br/>R-TrustTunnel"] --> V["Свой сервер<br/>tunnel"]
```

Стрелка значит «отдаёт данные или проверяет соседа», а не «всё свалено в одну базу».

---

## Основные проекты

### [Shapoclyack](https://github.com/onixus/Shapoclyack) · поиск и учёт уязвимостей

Находит внешние сервисы и дыры, привязывает находку к компьютеру или сервису, а не к случайному IP, и закрывает заявку только после повторной проверки.

Для кого: служба безопасности, которая устала от отчётов «мы починили» без доказательства.

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/onixus/Shapoclyack)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://github.com/onixus/Shapoclyack)
[![Wiki](https://img.shields.io/badge/вики%20на%20русском-181717?style=flat-square)](https://github.com/onixus/Shapoclyack/wiki)

### [Lariska](https://github.com/onixus/Lariska) · что стоит на компьютерах

Маленькая программа для Linux, Windows и macOS. Сообщает, какие программы и пакеты установлены, и не мешает обычной работе: на батарее ходит реже, логи без секретов.

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/onixus/Lariska)

### [BSDM-Proxy](https://github.com/onixus/bsdm-proxy) · шлюз для сайтов

Прокси на Rust: пропускает, режет или расшифровывает веб-трафик по правилам и отдаёт статистику отдельно от самого проксирования, чтобы учёт не тормозить путь пользователя.

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/onixus/bsdm-proxy)
[![тема](https://img.shields.io/badge/тема-SWG%20·%20прокси-111827?style=flat-square)](https://github.com/onixus/bsdm-proxy)

### [Ferrum](https://github.com/onixus/Ferrum) · контроль контейнеров

Смотрит на запуск приложений в Kubernetes и на то, что они делают уже после старта. Правила подписаны. Если новая политика сломалась, узел остаётся на последней рабочей.

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/onixus/Ferrum)
[![eBPF](https://img.shields.io/badge/eBPF-FFB000?style=flat-square&logo=linux&logoColor=black)](https://github.com/onixus/Ferrum)

### [Asmodeus](https://github.com/onixus/Asmodeus) · учебные атаки

Имитирует действия злоумышленника на синтетических данных: есть предел ущерба, аварийная остановка и замер, успела ли защита заметить. Это не инструмент для чужих сетей.

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/onixus/Asmodeus)

### [R-TrustTunnel](https://github.com/onixus/Rust-trustvpn) и [tunnel](https://github.com/onixus/tunnel) · свой VPN

Клиент на Rust для компьютера и Android и серверная консоль к нему. Протоколы: TrustTunnel, Hysteria 2, AmneziaWG 3. Клиент написан сам, а не как оболочка над чужой командной строкой. Это ещё development preview, не «поставил и забыл в проде».

[![клиент](https://img.shields.io/badge/клиент-Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/onixus/Rust-trustvpn)
[![сервер](https://img.shields.io/badge/сервер-Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/onixus/tunnel)

---

## Рядом, но не часть защиты

Эти репозитории полезны коллегам и в платформу безопасности не входят.

| Проект | Зачем |
| --- | --- |
| [EvaCal](https://github.com/onixus/EvaCal) | оценка трудозатрат и комплект документов по ГОСТ 34 |
| [Metis](https://github.com/onixus/Metis) | портфель продуктов: приоритеты, roadmap, экономика |
| [onixus.github.io](https://github.com/onixus/onixus.github.io) | эта же история, но со схемами и ролевыми сценариями |

---

## Картинки

Живая статистика публичных репозиториев. Если картинка не открылась, ниже есть схема без внешних сервисов.

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=onixus&show_icons=true&hide_border=true&theme=transparent&locale=ru&rank_icon=github" height="165" alt="Сводка GitHub: репозитории, коммиты, вклад"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=onixus&layout=compact&hide_border=true&theme=transparent&locale=ru&langs_count=6" height="165" alt="Языки по объёму кода в публичных репозиториях"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=onixus&theme=github-compact&hide_border=true&area=true&height=280" width="100%" alt="График коммитов за год"/>

</div>

На чём написана активная линейка. Это не подсчёт строк, а доля внимания: что сейчас реально двигается.

```mermaid
pie showData
    title Активная линейка, не байты кода
    "Rust: прокси, агент, контроль, VPN-клиент, учения" : 5
    "Python: учёт уязвимостей и VPN-сервер" : 2
    "Go и TypeScript: портфель и документы" : 2
```

Когда последний раз обновлялся публичный код. Дата — день последнего push, не обещание релиза.

| Когда | Что двигалось |
| --- | --- |
| декабрь 2026 | Shapoclyack, tunnel, R-TrustTunnel, Ferrum, BSDM-Proxy |
| ноябрь 2026 | Asmodeus, EvaCal |
| октябрь 2026 | Metis, Lariska, витрина |

---

## Как я это делаю

Коротко, без манифеста.

- **Одна программа — одна работа.** Учёт уязвимостей не становится ещё и VPN.
- **Заявка не равна починке.** Закрыто то, что повторная проверка больше не видит.
- **Опасные действия с предохранителем.** Учебная атака не должна уехать на боевые данные.
- **Можно прочитать.** Если систему нельзя объяснить на этой странице, её рано показывать.

Стек, если нужно инженеру: Rust, Python, eBPF, Kubernetes, Linux, свой VPN-транспорт. Подробные схемы — на [витрине](https://onixus.github.io).

---

<div align="center">

**[Все репозитории](https://github.com/onixus?tab=repositories)** · **[Витрина](https://onixus.github.io)** · **[Вики Shapoclyack](https://github.com/onixus/Shapoclyack/wiki)**

<sub>Страница профиля обновлена в декабре 2026 по публичным репозиториям. Закрытые части платформы здесь намеренно не перечислены.</sub>

</div>
