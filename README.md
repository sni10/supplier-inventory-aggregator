# Supplier Inventory Aggregator

[![Release](https://img.shields.io/github/v/release/sni10/supplier-inventory-aggregator?logo=github)](https://github.com/sni10/supplier-inventory-aggregator/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/sni10/supplier-inventory-aggregator/tests.yml?logo=githubactions&logoColor=white&label=tests)](https://github.com/sni10/supplier-inventory-aggregator/actions/workflows/tests.yml)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-7.1-000000?logo=symfony&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Консольний Kafka-консьюмер на Symfony: за завданням з Kafka забирає прайси та залишки постачальника з потрібного джерела, нормалізує колонки і публікує рядки назад у Kafka.

![schema](app-schema.png)

## Джерела (`type_id`)

| type_id | Джерело |
|---|---|
| 1 | Google Sheets |
| 2 / 4 | CSV / Excel по HTTP(S) |
| 3 | тека Google Drive |
| 5 | XML по SFTP (формат Morris) |
| 6 / 7 | Excel / CSV по SFTP |
| 8 | REST API з JWT |
| `null` | кілька джерел, склеєних за ключем (`upc`) |

Доступи: Google — `credentials.json` / `token.json`, SFTP — `sftp_config.json`, REST — `rest.json` / `rest.tokens.json` (за `supplier_id`). У `docker/configs-data/` лежать заглушки для збірки образу.

## Вхідне повідомлення

```json
{
  "supplier_id": 123,
  "type_id": 1,
  "source": "<id таблиці, URL або ім'я файлу>",
  "range": "A1:Z1000",
  "column_map_rules": {"product_name": "name", "price": "cost"},
  "version": 1
}
```

Для `type_id: null` поле `source` — масив `{type_id, filename, key, fields, range}`.

## Запуск

```bash
cp .env.example .env.test
make init          # build + up (test-оточення, Xdebug)
make consume       # bin/console app:consume
make test          # PHPUnit
make help          # усі команди
```

Prod: `.env.prod` і `make prod-up`. У контейнері консьюмер тримає supervisord.

## Устрій

- `Command/ConsumerCommand` — точка входу `app:consume`
- `Service/Aggregator` — вибір хендлера за `type_id`, склейка multi-source
- `Service/InputHandler/*` — Strategy під кожен тип джерела
- `Service/Transport` — HTTP і SFTP, `Service/Factory` — збірка SFTP / REST за постачальником
- `Service/Mapper` — `column_map_rules`, `Service/Kafka` — consumer / producer

Тести на PR у `dev`, реліз `vX.Y.Z` — автоматично при мержі `stage` → `main`.
