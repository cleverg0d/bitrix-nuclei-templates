# Changelog

Все значимые изменения в проекте будут документированы в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
и проект следует [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Новые шаблоны для тестирования
- Улучшенная документация

### Changed
- Обновлены существующие шаблоны

### Fixed
- Исправлены ложные срабатывания

## [1.0.0] - 2025-01-01

### Added
- **30+ специализированных шаблонов** для Bitrix CMS
- **Структурированная организация** по типам уязвимостей
- **SQL Injection шаблоны** для всех компонентов
- **RCE шаблоны** через различные функции PHP
- **SSRF шаблоны** с различными протоколами
- **File Upload шаблоны** для всех эндпоинтов
- **CSRF шаблоны** без токенов
- **XSS шаблоны** для компонентов
- **Path Traversal шаблоны** для всех эндпоинтов
- **XXE шаблоны** через XML обработку
- **Deserialization шаблоны** для Object Injection
- **Information Disclosure шаблоны** с исправленными ложными срабатываниями
- **Open Redirect шаблоны**
- **CVE-2022-27228** шаблон
- **CVE 2025** шаблоны для новых уязвимостей

### Features
- **Префиксы по типам уязвимостей** для удобной фильтрации
- **Точное обнаружение** без ложных срабатываний
- **Покрытие всех основных уязвимостей** Bitrix
- **Готовность к продакшн использованию**

### Technical
- **Исправлены ложные срабатывания** в info disclosure шаблонах
- **Улучшены matchers** для точности обнаружения
- **Добавлены исключения** для HTML-страниц
- **Оптимизирована структура** файлов

### Documentation
- **Подробный README** с примерами использования
- **Руководство по установке** и настройке
- **Примеры команд** для различных сценариев
- **Описание всех шаблонов** и их назначения
- **Рекомендации по безопасности** и этичному использованию

### Files Added
- `README.md` - Основная документация
- `LICENSE` - MIT лицензия
- `CONTRIBUTING.md` - Руководство для контрибьюторов
- `CHANGELOG.md` - История изменений
- `.gitignore` - Исключения для Git

### Templates Added
- `SQLI-bitrix-sql-injection.yaml`
- `RCE-bitrix-rce-vulnerabilities.yaml`
- `DESER-bitrix-deserialization.yaml`
- `XXE-bitrix-xxe-vulnerabilities.yaml`
- `LFI-bitrix-path-traversal.yaml`
- `CSRF-bitrix-csrf-vulnerabilities.yaml`
- `SSRF-bitrix-ssrf-advanced.yaml`
- `UPLOAD-bitrix-upload-vulnerabilities.yaml`
- `XSS-bitrix-map-google-xss.yaml`
- `REDIRECT-bitrix-open-redirect.yaml`
- `INFO-bitrix-info-disclosure-simple.yaml`
- `MULTI-bitrix-ultimate-checks.yaml`
- `MULTI-bitrix-vulns-core.yaml`
- И многие другие...

## [0.1.0] - 2024-12-01

### Added
- Базовые шаблоны для тестирования Bitrix
- Начальная структура проекта

---

## Типы изменений

- **Added** - для новых функций
- **Changed** - для изменений в существующих функциях
- **Deprecated** - для функций, которые скоро будут удалены
- **Removed** - для удаленных функций
- **Fixed** - для исправления ошибок
- **Security** - для исправлений уязвимостей 