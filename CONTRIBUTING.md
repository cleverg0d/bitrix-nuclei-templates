# Contributing to Bitrix Nuclei Templates

Спасибо за интерес к нашему проекту! Мы приветствуем вклад от сообщества.

## 🚀 Как внести вклад

### 1. Подготовка окружения

```bash
# Fork и клонирование репозитория
git clone https://github.com/your-username/bitrix-nuclei-templates.git
cd bitrix-nuclei-templates

# Создание новой ветки
git checkout -b feature/your-feature-name
```

### 2. Создание нового шаблона

При создании нового шаблона следуйте этим правилам:

#### Структура файла
```yaml
id: bitrix-your-vulnerability-type

info:
  name: Bitrix Your Vulnerability Type
  author: your-name
  severity: high/medium/low/info
  description: |
    Описание уязвимости и что проверяет шаблон
  tags: bitrix,vulnerability-type,relevant-tags

requests:
  - method: GET/POST
    path:
      - "{{BaseURL}}/path/to/endpoint"
    matchers:
      - type: word/regex/dsl
        name: matcher-name
        words:
          - "expected-response"
```

#### Правила именования
- Используйте префиксы по типам уязвимостей: `SQLI-`, `RCE-`, `SSRF-`, etc.
- Имя файла должно быть описательным: `SQLI-bitrix-sql-injection.yaml`
- ID должен быть уникальным и описательным

#### Severity levels
- **Critical**: RCE, File Upload, критические уязвимости
- **High**: SQL Injection, SSRF, Path Traversal
- **Medium**: CSRF, XSS, Information Disclosure
- **Info**: Debug info, configuration files

### 3. Тестирование шаблона

```bash
# Валидация синтаксиса
nuclei -validate -t your-template.yaml

# Тестирование на демо-сайте
nuclei -t your-template.yaml -u https://demo-site.com

# Проверка на ложные срабатывания
nuclei -t your-template.yaml -u https://non-vulnerable-site.com
```

### 4. Избежание ложных срабатываний

- Используйте точные matchers
- Исключайте HTML-страницы для info disclosure
- Добавляйте условия для статус-кодов
- Тестируйте на различных сайтах

### 5. Commit и Pull Request

```bash
# Добавление файлов
git add your-template.yaml

# Commit с описательным сообщением
git commit -m "Add SQLI template for Bitrix vote component"

# Push в вашу ветку
git push origin feature/your-feature-name
```

#### Правила для commit сообщений
- Используйте префиксы: `Add:`, `Fix:`, `Update:`, `Remove:`
- Будьте краткими, но описательными
- Указывайте тип уязвимости

## 📋 Checklist для Pull Request

- [ ] Шаблон прошел валидацию
- [ ] Протестирован на демо-сайте
- [ ] Проверен на ложные срабатывания
- [ ] Следует правилам именования
- [ ] Имеет правильную структуру
- [ ] Включает описание и теги
- [ ] Обновлена документация (если необходимо)

## 🐛 Сообщение об ошибках

При создании Issue укажите:

1. **Описание проблемы**
2. **Шаги для воспроизведения**
3. **Ожидаемое поведение**
4. **Фактическое поведение**
5. **Версия Nuclei**
6. **Операционная система**

## 💡 Предложения улучшений

Мы приветствуем идеи по улучшению:

- Новые типы уязвимостей
- Улучшение существующих шаблонов
- Оптимизация производительности
- Улучшение документации

## 📞 Получение помощи

Если у вас есть вопросы:

- Создайте Issue с тегом `question`
- Напишите в Discussions
- Обратитесь к документации Nuclei

## 🏆 Признание вклада

Все контрибьюторы будут упомянуты в:
- README файле
- Release notes
- Contributors секции

Спасибо за ваш вклад в безопасность! 🛡️ 