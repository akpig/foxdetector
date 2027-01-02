# <img src="../assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector · Бесплатные подписки на прокси-узлы

FoxDetector — бесплатный сервис, который собирает прокси-узлы из открытых источников и проверяет каждый из них отдельно с помощью Xray и sing-box. Здесь можно получить подписки для Clash/Mihomo, V2Ray и sing-box и посмотреть результаты проверок по протоколу или региону выхода.

**[Открыть топ-500 и получить подписку](https://www.foxdetector.com/ru-ru/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[Места выхода](https://www.foxdetector.com/ru-ru/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [Руководство по настройке клиентов](https://www.foxdetector.com/ru-ru/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github)

**Языки**  
[English](../README.md) · [العربية](../ar/README.md) · [简体中文](../zh-cn/README.md) · [繁體中文](../zh-hant/README.md) · [日本語](../ja/README.md) · [فارسی](../fa-ir/README.md) · **Русский** · [Türkçe](../tr-tr/README.md) · [اردو](../ur-pk/README.md) · [Tiếng Việt](../vi-vn/README.md)

[Топ-500](top500.md) · [Места выхода](countries/README.md) · [Протоколы](protocols/README.md)

## Последний снимок данных

**Завершение последней проверки** · 2027-01-02 00:29:01 UTC

**Узлы, прошедшие проверку** · 6142  
**Места выхода** · 71  
**Протоколы** · 7  
**Рекомендуемые узлы** · 500  
**Всего узлов** · 88142  
**Уникальные узлы** · 50341  
**Стабильные** · 5395  
**Протоколы** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**Успешные тесты** · 95.4% (81580/85543)  
**Выбранное ядро** · Xray 5645 · sing-box 497 · Неизвестно 0

[Статистика](https://www.foxdetector.com/ru-ru/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## Какую подписку выбрать?

| Клиент | Формат | Инструкция |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [Инструкция](https://www.foxdetector.com/ru-ru/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [Инструкция](https://www.foxdetector.com/ru-ru/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [Инструкция](https://www.foxdetector.com/ru-ru/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Для Clash / Mihomo выберите полный профиль YAML, для sing-box — полную конфигурацию JSON, а для v2rayN и других совместимых клиентов — подписку в формате Base64. Используйте формат, который поддерживает ваш клиент.

## Первые позиции мирового топ-500

| Место | Узел | Место выхода | Протокол | Задержка и место проверки | Успехи подряд | Недавние проверки |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 Канада · G41R | 🇨🇦 Канада | Shadowsocks | 94 ms (🇫🇷 Франция) | 20 | 28/28 |
| 2 | 🇱🇺 Люксембург · 9P8G | 🇱🇺 Люксембург | Shadowsocks | 13 ms (🇫🇷 Франция) | 20 | 22/22 |
| 3 | 🇩🇪 Германия · MGZ3 | 🇩🇪 Германия | Shadowsocks | 18 ms (🇫🇷 Франция) | 20 | 28/28 |
| 4 | 🇪🇪 Эстония · V09P | 🇪🇪 Эстония | Shadowsocks | 11 ms (🇫🇷 Франция) | 20 | 28/28 |
| 5 | 🇺🇸 Соединенные Штаты · Z1P8 | 🇺🇸 Соединенные Штаты | Shadowsocks | 84 ms (🇫🇷 Франция) | 20 | 28/28 |

[Посмотреть полный рейтинг и способы импорта](https://www.foxdetector.com/ru-ru/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [Открыть предварительный список](top500.md)

## Частые вопросы

### Какую подписку выбрать?

Для Clash / Mihomo выберите полный профиль YAML, для sing-box — полную конфигурацию JSON, а для v2rayN и других совместимых клиентов — подписку в формате Base64. Используйте формат, который поддерживает ваш клиент.

### Что означает «все доступные узлы»?

Это узлы выбранной категории, которые остаются в текущем списке и прошли последнюю действительную проверку.

### Это самые быстрые узлы?

Нет. Сначала учитываются серия успешных проверок и разброс задержки, затем текущая задержка, успешные точки измерения и время последнего успеха.

### Почему число узлов зависит от клиента?

Клиенты поддерживают разные сочетания протоколов, транспортов и параметров безопасности. Несовместимые узлы исключаются.

### Что делать, если после импорта подписки нет узлов?

Проверьте, поддерживает ли клиент формат ссылки, затем обновите и включите импортированный профиль или группу подписок. Если список по-прежнему пуст, проверьте поддержку протоколов и настроек транспорта узлов. На сайте указано время последней проверки. Даже ранее проверенный узел может стать недоступным.

### Отказ от гарантий

Операторы могут вести журнал соединений. Проверьте оператора и разрешения. Не передавайте секреты через ненадёжные узлы. Отзовите раскрытые ключи.

[Открыть FoxDetector](https://www.foxdetector.com/ru-ru/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [Как проходят проверки](https://www.foxdetector.com/ru-ru/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

