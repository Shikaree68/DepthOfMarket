<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# DepthOfMarket

[![CI](https://github.com/Shikaree68/DepthOfMarket/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/DepthOfMarket/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Учебное тестовое задание: стакан заявок (order book) на C++20. Поддерживает
добавление, изменение и удаление заявок и выборку лучших цен; в `main`
запускаются проверки `OrderBookTester`.

## Возможности

- Добавление заявки с ценой, количеством и направлением.
- Изменение количества существующей заявки.
- Удаление заявки по идентификатору.
- Получение лучших заявок (`GetTopOrders`).
- Генератор тестовых заявок и набор assert-проверок.
- Сборка через CMake, C++20, `-pthread` на GCC/Clang.

## Сборка и запуск

```bash
cmake -S . -B build
cmake --build build
./build/OrderBook        # Linux/macOS
build\OrderBook.exe      # Windows
```

При запуске выполняются тесты `TestAddOrder`, `TestChangeAmountOfOrder`,
`TestDeleteOrder` и `TestGetTopOrders`; успешное завершение — код 0.

## Структура

- `Order.*` — модель заявки.
- `OrderBook.*` — контейнер заявок и операции над ними.
- `Generator.*` — генерация тестовых данных.
- `Tester.*` — assert-проверки.
- `main.cpp` — запуск тестов.
- `CMakeLists.txt` — сборка.

## English

A study order book in C++20: add, change and delete orders, query the best
prices, plus a test generator and assert-based checks run from `main`. Build
with CMake (`cmake -S . -B build && cmake --build build`) and run
`build/OrderBook`. This is an educational test assignment, not a trading
system.

## Лицензия

MIT — см. [LICENSE](LICENSE).
