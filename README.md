# Real Mikrotik Backup System

> **Форк.** Автор проекта — [AntonAndreevichMoroz](https://github.com/AntonAndreevichMoroz/RealMikrotikBackup). Автор форка раньше использовал эту систему. Теперь он использует свою замену: HNM, переписанный с нуля на Python (закрытый репозиторий).

**Real Mikrotik Backup создаёт и хранит резервные копии оборудования MikroTik в одном месте.** Система показывает, что изменилось в конфигурации.

Для кого: инженеры сети, которые отвечают за MikroTik.

![https://img.shields.io/badge/Powered_by-Yii_Framework-green.svg?style=flat](https://img.shields.io/badge/Powered_by-Yii_Framework-green.svg?style=flat)
![https://img.shields.io/badge/Powered_by-N8N-orange.svg?style=flat](https://img.shields.io/badge/Powered_by-N8N-orange.svg?style=flat)

## Возможности

- Создание бинарных и экспортных резервных копий
- Возможность скрыть чувствительные (HIDE_SENSITIVE) данные при экспорте
- Запуск процесса резервного копирования по расписанию и в ручном режиме
- Запуск бекапа вручную для индивидуального устройства
- Автоматическое удаление старых бинарных резервных копий
- Отправка текстового бекапа в Git для контроля изменения конфигураций
- Возможность временно отключить устройство, исключая их из процесса резервного копирования

## Как начать

Прочитай про установку на странице [Установки в Wiki](https://github.com/AntonAndreevichMoroz/RealMikrotikBackup/wiki/%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0)

## Скриншоты

Каждый снимок показывает одну страницу системы.

Страница просмотра всех устройств

![Страница просмотра всех устройств](assets/alldevices.png)

Страница просмотра отдельного устройсва

![Страница просмотра отдельного устройсва](assets/viewdevice.png)

Страница из репозитория Git с отображением изменений

![Страница из репозитория Git с отображением изменений](assets/viewchangesconfig.png)
