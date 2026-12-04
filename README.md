<p align="center">
  <img src="docs/images/lucid-blocks-banner.png" alt="Lucid Blocks NX — LAN-мир из блоков" width="1200">
</p>

<h1 align="center">Lucid Blocks — NX</h1>

<p align="center">
  Неофициальный порт Lucid Blocks для Nintendo Switch с полноценным NSP-установщиком и LAN-кооперативом для 2–4 игроков.
</p>

<p align="center">
  <a href="https://github.com/Dimasick-git/LUCID-BLOCKS-NX/releases">Скачать сборку</a> ·
  <a href="docs/INSTALL_RU.md">Установка</a> ·
  <a href="CHANGELOG.md">История изменений</a> ·
  <a href="https://github.com/Dimasick-git/LUCID-BLOCKS-NX/issues">Сообщить об ошибке</a>
</p>

> **Экспериментальный порт.** Это неофициальный выпуск Lucid Blocks. Устанавливай его только на консоль и программную конфигурацию, которыми управляешь сам, и обязательно сохраняй резервную копию сохранений.

## О проекте

Lucid Blocks NX — порт игры Lucid Blocks для Nintendo Switch. В репозитории находятся исходные изменения движка, патчи, загрузчик, инструменты упаковки и документация. Готовая сборка распространяется цельным NSP-файлом, который устанавливается через DBI.

Игровой пакет сжимается без потери данных примерно с **1,50 ГБ до 815 МБ**. Ресурсы читаются из установленного приложения, поэтому распаковывать весь пакет на microSD при запуске не требуется.

## Возможности

- LAN-кооператив для **2–4 консолей Nintendo Switch**.
- Создание и автоматический поиск комнаты без ручного ввода IP-адреса.
- Общий мир, близкий спавн и отдельные сохранения гостя.
- Синхронизация блоков, предметов, внешности, действий, боя, смерти и поднятия игрока.
- 321 подготовленный меш предметов с повторным использованием общей геометрии.
- Облегчённый рендер воды, матовое освещение блоков и отключённые локальные тени.
- Поддержка SaltyNX и FPSLocker.
- Английский и русский язык интерфейса.

## Производительность

Используемый профиль рассчитан на практичную работу на Switch: масштаб рендера 75%, дальность 32 блока и минимальные дополнительные эффекты.

| Конфигурация | Наблюдаемый результат |
| --- | --- |
| Стоковые настройки, без разгона | **30–40 FPS** |
| Система с разгоном | **60+ FPS** |

Результат зависит от сцены, состояния мира, количества игроков, сетевой активности и конкретной системной конфигурации. Стабильные 60 FPS без разгона не обещаются.

## Установка

1. Открой раздел [релизов](https://github.com/Dimasick-git/LUCID-BLOCKS-NX/releases) и скачай последнюю доступную сборку NSP.
2. Установи NSP через DBI на каждую консоль, которая будет подключаться к LAN-комнате.
3. Запусти установленную игру с HOME. 

Для совместной игры на всех консолях должна быть установлена одна и та же сборка. (LAN play) Интернет-комнаты не поддерживаются. Папку `/switch/lucid-blocks/LucidBlocksNX/` удалять нельзя: в ней находятся сохранения, настройки и записываемый кеш. Подробности находятся в [инструкции по установке](docs/INSTALL_RU.md).

## Разработка

Порт основан на Godot/Horizon, GLES Compatibility и статически подключённом gdblocks с двойной точностью. В репозитории есть патчи, загрузчик, инструменты сборки и проверки. Игровые пакеты, ключи консоли и личные сохранения в Git не включаются.

- [Сборка и проверки](docs/DEVELOPMENT_RU.md)
- [Статус проверки сборки](docs/BUILD_STATUS.md)
- [Формат сжатого пакета](docs/PACK_FORMAT.md)
- [Авторы и сторонний код](Credits.md)

## Важно

Оригинальная игра — [Lucid Blocks в Steam](https://store.steampowered.com/app/3495730/). Этот порт не является официальным выпуском разработчиков оригинальной игры и не связан с Nintendo.

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**Lucid Blocks NX** — часть **Ryazhenka CFW**, раздел «🎮 Порты игр».

- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
