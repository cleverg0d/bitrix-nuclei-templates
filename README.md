# Bitrix CMS Nuclei Templates

Полный набор шаблонов Nuclei для тестирования уязвимостей CMS Bitrix. Коллекция включает в себя 34 специализированных шаблона, покрывающих все основные типы уязвимостей, от критических RCE до информационных утечек.

## 🎯 Особенности

- **34 специализированных шаблона** для Bitrix CMS
- **Структурированная организация** по типам уязвимостей
- **Точное обнаружение** без ложных срабатываний
- **Покрытие всех основных уязвимостей** Bitrix
- **Готовность к продакшн использованию**

## 📁 Структура именования

Все файлы имеют префиксы по типам уязвимостей для удобной фильтрации:

- **SQLI-** - SQL Injection
- **RCE-** - Remote Code Execution  
- **DESER-** - Deserialization
- **XXE-** - XML External Entity
- **LFI-** - Local File Inclusion / Path Traversal
- **CSRF-** - Cross-Site Request Forgery
- **SSRF-** - Server-Side Request Forgery
- **UPLOAD-** - File Upload
- **XSS-** - Cross-Site Scripting
- **REDIRECT-** - Open Redirect
- **INFO-** - Information Disclosure
- **MULTI-** - Множественные типы уязвимостей

## 📋 Созданные шаблоны

### Множественные уязвимости (MULTI-)
- `MULTI-bitrix-ultimate-checks.yaml` - Комплексные проверки уязвимостей
- `MULTI-bitrix-vulns-core.yaml` - Основные уязвимости (XSS, SSRF, LFI)

### SQL Injection (SQLI-)
- `SQLI-bitrix-sql-injection.yaml` - SQL инъекции во всех компонентах

### Remote Code Execution (RCE-)
- `RCE-bitrix-rce-vulnerabilities.yaml` - RCE через различные функции PHP

### Deserialization (DESER-)
- `DESER-bitrix-deserialization.yaml` - Уязвимости десериализации

### XML External Entity (XXE-)
- `XXE-bitrix-xxe-vulnerabilities.yaml` - XXE атаки через XML

### Local File Inclusion (LFI-)
- `LFI-bitrix-path-traversal.yaml` - Path traversal во всех эндпоинтах

### Cross-Site Request Forgery (CSRF-)
- `CSRF-bitrix-csrf-vulnerabilities.yaml` - CSRF без токенов
- `CSRF-2025-06581-bitrix-sessid-bypass.yaml` - CSRF bypass через sessid

### Server-Side Request Forgery (SSRF-)
- `SSRF-bitrix-ssrf-advanced.yaml` - Расширенные SSRF с разными протоколами
- `SSRF-bitrix-html-editor-ssrf.yaml` - SSRF через HTML editor
- `SSRF-bitrix-urlpreview-ssrf.yaml` - SSRF через URL preview

### File Upload (UPLOAD-)
- `UPLOAD-bitrix-upload-vulnerabilities.yaml` - File upload во всех компонентах
- `UPLOAD-bitrix-cve-2022-27228.yaml` - CVE-2022-27228 File Upload
- `UPLOAD-bitrix-html-editor-upload-check.yaml` - Upload через HTML editor
- `UPLOAD-bitrix-vm-restore-upload.yaml` - Upload через VM restore
- `UPLOAD-bitrix-webdav-upload.yaml` - Upload через WebDAV
- `UPLOAD-2025-06613-bitrix-html-editor-action.yaml` - HTML editor action уязвимость

### Cross-Site Scripting (XSS-)
- `XSS-bitrix-map-google-xss.yaml` - XSS в Google Maps компоненте

### Open Redirect (REDIRECT-)
- `REDIRECT-bitrix-open-redirect.yaml` - Open redirect уязвимости

### Information Disclosure (INFO-)
- `INFO-bitrix-info-disclosure-simple.yaml` - Утечки информации (исправленная версия)
- `INFO-bitrix-common-checks.yaml` - Общие проверки экспозиции
- `INFO-bitrix-extras-checks.yaml` - Дополнительные проверки
- `INFO-bitrix-composite-data.yaml` - Composite data уязвимость
- `INFO-bitrix-initphp-access.yaml` - Доступ к init.php
- `INFO-bitrix-misc-paths.yaml` - Различные пути
- `INFO-bitrix-sessid-get.yaml` - Получение sessid
- `INFO-bitrix-updater-log-disclosure.yaml` - Утечка логов updater
- `INFO-2025-06612-bitrix-composite-data.yaml` - Composite data уязвимость 2025
- `INFO-2025-06614-bitrix-show-include-exec-time.yaml` - Debug информация 2025

## 🚨 Категории уязвимостей

### Критические (Critical)
- **RCE уязвимости** - eval, system, exec, shell_exec, passthru, backticks
- **File Upload уязвимости** - Загрузка PHP файлов
- **CVE-2022-27228** - Известная уязвимость загрузки файлов

### Высокие (High)
- **SQL Injection** - Во всех компонентах Bitrix
- **SSRF уязвимости** - С различными протоколами (file://, dict://, ftp://, gopher://)
- **Path Traversal** - Во всех эндпоинтах
- **XXE уязвимости** - RSS, XML, SOAP, WebDAV
- **Deserialization** - Object Injection атаки

### Средние (Medium)
- **CSRF уязвимости** - Без токенов во всех компонентах
- **Information Disclosure** - Debug, configs, logs
- **XSS уязвимости** - В компонентах

### Информационные (Info)
- **Debug информация** - Время выполнения, ошибки
- **Конфигурационные файлы** - Настройки БД
- **Общие проверки экспозиции** - Доступные эндпоинты

## 🛠️ Установка и использование

### Установка
```bash
# Клонируйте репозиторий
git clone https://github.com/your-username/bitrix-nuclei-templates.git

# Перейдите в директорию
cd bitrix-nuclei-templates
```

### Базовое использование
```bash
# Запуск всех шаблонов Bitrix
nuclei -t ./bitrix-templates/ -u https://target.com

# Запуск только критических уязвимостей
nuclei -t ./bitrix-templates/ -u https://target.com -severity critical

# Запуск конкретного типа уязвимостей
nuclei -t ./bitrix-templates/ -u https://target.com -tags sql-injection
nuclei -t ./bitrix-templates/ -u https://target.com -tags rce
nuclei -t ./bitrix-templates/ -u https://target.com -tags ssrf

# Запуск конкретного шаблона
nuclei -t ./bitrix-templates/SQLI-bitrix-sql-injection.yaml -u https://target.com
```

### Продвинутое использование
```bash
# Запуск с сохранением результатов
nuclei -t ./bitrix-templates/ -u https://target.com -o results.txt

# Запуск с подробным выводом
nuclei -t ./bitrix-templates/ -u https://target.com -v

# Запуск с ограничением скорости
nuclei -t ./bitrix-templates/ -u https://target.com -rate-limit 150

# Запуск с кастомными заголовками
nuclei -t ./bitrix-templates/ -u https://target.com -H "User-Agent: CustomBot"
```

### Фильтрация по типам уязвимостей
```bash
# Только SQL инъекции
nuclei -t ./bitrix-templates/SQLI-*.yaml -u https://target.com

# Только RCE уязвимости
nuclei -t ./bitrix-templates/RCE-*.yaml -u https://target.com

# Только SSRF уязвимости
nuclei -t ./bitrix-templates/SSRF-*.yaml -u https://target.com

# Только File Upload уязвимости
nuclei -t ./bitrix-templates/UPLOAD-*.yaml -u https://target.com
```

## 📊 Покрытие уязвимостей

### ✅ Полностью покрыто:
- **SQL Injection** - Все компоненты (vote, forum, blog, catalog, sale)
- **RCE** - eval, system, exec, shell_exec, passthru, backticks, data:// wrapper, php://filter
- **Deserialization** - Object Injection во всех компонентах
- **XXE** - RSS, XML, SOAP, WebDAV, компоненты
- **Path Traversal** - Все эндпоинты (imagepg, vfs, html_editor, компоненты)
- **CSRF** - Без токенов во всех компонентах
- **SSRF** - Все протоколы (file://, dict://, ftp://, gopher://)
- **File Upload** - Все эндпоинты (html_editor, webdav, компоненты, модули)
- **XSS** - Компоненты (mobileapp.list, photogallery_user, map.google.view)
- **Open Redirect** - redirect.php, localredirect.php
- **Information Disclosure** - Debug, configs, logs, temp files, backups
- **CVE-2022-27228** - File Upload уязвимость
- **CVE 2025** - Новые уязвимости 2025 года

### 🔧 Исправленные проблемы:
- **Ложные срабатывания** - Исключены HTML-страницы
- **Точность обнаружения** - Улучшены matchers
- **Структура файлов** - Логичная организация по типам

## 🧪 Тестирование

### Пример результатов сканирования
```bash
[bitrix-deserialization:deserialization-vote] [http] [high] https://target.com/bitrix/components/bitrix/vote.result.new/ajax.php
[bitrix-ssrf-advanced:ssrf-html-editor-gopher] [http] [high] https://target.com/bitrix/tools/html_editor_action.php
[bitrix-csrf-vulnerabilities:csrf-vote] [http] [medium] https://target.com/bitrix/components/bitrix/vote.result.new/ajax.php
```

### Валидация шаблонов
```bash
# Проверка синтаксиса всех шаблонов
nuclei -validate -t ./bitrix-templates/

# Тестирование на демо-сайте
nuclei -t ./bitrix-templates/ -u https://demo-bitrix-site.com
```

## 🔒 Безопасность

### Важные замечания:
- Используйте только на системах, на которые у вас есть разрешение
- Некоторые шаблоны могут быть инвазивными
- Рекомендуется тестирование в изолированной среде
- Соблюдайте местные законы и этические принципы

### Рекомендации по использованию:
- Начинайте с информационных шаблонов
- Используйте ограничение скорости для избежания блокировки
- Сохраняйте логи для анализа
- Уведомляйте администраторов о тестировании

## 🤝 Вклад в проект

Мы приветствуем вклад в развитие проекта! 

### Как внести вклад:
1. Fork репозитория
2. Создайте feature branch (`git checkout -b feature/amazing-feature`)
3. Commit изменения (`git commit -m 'Add amazing feature'`)
4. Push в branch (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

### Что можно улучшить:
- Добавить новые уязвимости
- Улучшить существующие шаблоны
- Добавить документацию
- Исправить ложные срабатывания
- Оптимизировать производительность

## 📝 Лицензия

Этот проект распространяется под лицензией MIT. См. файл `LICENSE` для подробностей.

## ⚠️ Отказ от ответственности

Этот инструмент предназначен только для образовательных целей и тестирования безопасности на системах, на которые у вас есть явное разрешение. Авторы не несут ответственности за любое неправомерное использование.

## 📞 Поддержка

Если у вас есть вопросы или предложения:
- Создайте Issue в GitHub
- Напишите на email: your-email@example.com
- Присоединитесь к нашему Discord серверу

## 🙏 Благодарности

- Команде ProjectDiscovery за Nuclei
- Сообществу Bitrix за документацию
- Всем контрибьюторам проекта

---

**⭐ Если этот проект вам помог, поставьте звездочку на GitHub!** 