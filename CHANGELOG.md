# Changelog

Все заметные изменения пакета `karelwintersky/arris.request`.
Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/), версионирование — [SemVer](https://semver.org/lang/ru/).
Изменения версий 0.99.0–0.99.2 — в истории git.

## [1.0.0] — 2026-12-08

Первый стабильный релиз. Публичный API зафиксирован контрактами
`Arris\RequestInterface` и `Arris\Request\DatasetInterface`;
ломающие изменения теперь возможны только в мажорной версии.

### Added

- `CHANGELOG.md`.
- `declare(strict_types=1)` в `Arris\Request\Dataset`.

### Changed

- `phpunit.xml`: включены `failOnWarning` и `failOnDeprecation` — warning/deprecation
  теперь валят прогон тестов.
- dev-зависимость `phpunit/phpunit` обновлена с `^10` до `^11` (требует PHP >= 8.2).

### Removed

- Неиспользуемый импорт `InvalidArgumentException` в `Arris\Request\Dataset`.

## [0.99.3] — 2026-12-08

### Changed

- `Request::asString()` / `asStr()`: array, ресурс или объект без `__toString()`
  теперь возвращают default-строку (или `''`) вместо warning'а
  `Array to string conversion` и значения `"Array"`.
- `Request::asEmail()` / `asUrl()`: default-значение приводится к строке безопасно.
- `Request::asText()`: использует `asString()`, поэтому не эмитит warning
  на нестроковых значениях.

### Fixed

- `Request::asText()` с `allowHtml()` на невалидном UTF-8: `preg_replace()`
  больше не возвращает `null` в дальнейшие вызовы — `TypeError` устранён.
  Неудачная замена с модификатором `/u` трактуется как «без изменений».
