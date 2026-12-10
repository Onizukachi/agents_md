# LT-56402: синк бронирований динамики — прогресс

Ветка: `feature/LT-56402-dynamic-booking-sync` (от `origin/develop` d9dc4b84a). Задача в Tracker переведена в «В работе».

## Сделано

- Миграции `20261210070256_create_dynamic_bookings` и `20261210070304_create_dynamic_booking_components` (сгенерированы
  `rails generate migration`, версии уникальны; внешний ключ компонентов на бронь). `db/schema.rb` восстановлен из git и
  дополнен вручную в старом формате (две таблицы, внешний ключ, версия `2026_12_10_070304`). Миграции применены в dev-БД,
  тестовая БД пересоздана (`db:drop db:create db:schema:load`).
- Модели `DynamicBooking` и `DynamicBookingComponent`, фабрики, черновые переводы в `ru.yml` (`activerecord.models`,
  `activerecord.attributes`, `admin.dynamic_booking_sync`).
- `DynamicBookings::Parser` (ответ v2 в атрибуты строк), `DynamicBookings::Sync` (проверка заказа, запрос `BookingInfoV2`,
  апсерт в одной транзакции, `Sync.syncable?`), `DynamicBookingSyncWorker`.
- Хук в `Order`: константа `DYNAMIC_BOOKING_SYNC_STATES`, `after_update` запоминает смену `state` в целевое состояние,
  `after_update_commit` ставит воркер, ошибка постановки идёт в Sentry (по образцу снимка поставщика LT-54873).
- Админка: в панели «Копоненты динамики» время последней синхронизации и кнопка «синхронизировать с динамикой»
  (`member_action :sync_dynamic_booking`). Проверена временным request-спеком (страница 200, кнопка и тексты, POST ставит
  воркер, заказ с числовым номером получает отказ); спек удалён по правилу проекта.
- Термин «Dynamic Booking» добавлен в `CONTEXT.md`.
- Спеки: `spec/services/dynamic_bookings/sync_spec.rb` (26), `spec/models/order_dynamic_booking_sync_spec.rb` (22),
  `spec/workers/dynamic_booking_sync_worker_spec.rb` (3), `spec/workers/order_status_checker_spec.rb` (1), пример в
  `spec/workers/stale_orders_closer_spec.rb`, фикстура `spec/fixtures/dynamic_bookings/booking_info_v2_fresh.json`
  (по ответу прода для `E2TKSTT` без персональных данных). Вместе с `spec/models/order_spec.rb`, `order_suppliers_spec` и
  `order_supplier_snapshot_worker_spec`: 236 примеров, 0 падений; 39 смежных спеков по заказам динамики вместе с новыми: 1119 примеров, 0 падений. Rubocop по новым файлам чистый; замечания в
  `order.rb` и `admin/orders.rb` относятся к старому коду.

## Rejected / changed

Решения, отличающиеся от `SPEC.md`:

- `bundle_id` хранит короткий `bundle.id` (например `208285`), а не длинную строку `bundle.bundle_id` из ответа: та составная
  и может быть длиннее колонки `string`.
- Сумма без валюты становится NULL у всех денежных полей (не только у `initial_supply_price_without_commission`): в ответе
  недоступная цена приходит как сумма 0 с пустой валютой.
- `supplier_id` компонента берётся из узла заказа, а при его отсутствии из `component.supplier_id` (в данных прода они
  совпадали).
- Услуга без `id` в таблицу не попадает: ключ строки — `service_id`.
- Воркер наследует `ApplicationWorker` (как `DynamicPackagesReportWorker`): на стендах он выполняется сразу, а не через
  очередь. Поэтому действие кнопки перехватывает исключение, шлёт его в Sentry и показывает менеджеру текст ошибки вместо
  страницы 500.
- Фикстуры перебронированной брони, трансферов, заказа с несколькими услугами и частичного отказа собраны в спеке
  по структуре контракта и срезу путей (реальных полных ответов для них нет); реальной по форме только свежая бронь.

## Ревью (review gate)

Нативный `code-review` и фокусный companion на `ad8bd679d`. Исправлено по результатам:

- `got_back` из `OrderStatusChecker` и `StaleOrdersCloser` ставится через `update_column`, хук `after_update` не срабатывает:
  синк после поездки не запускался бы автоматически. `Order#enqueue_dynamic_booking_sync` сделан публичным и вызывается из
  обоих мест рядом с остальными побочными эффектами `got_back`; добавлены спеки (проверено, что без вызова они падают).
- Воркер получил `on_conflict: { client: :log, server: :reschedule }`: без него `until_and_while_executing` молча отбрасывал
  синк, пришедший во время выполнения такого же, а спек требует не терять последнее состояние (сценарий 16).
  Разбор опции гемом проверен в рантайме.
- Убран `sidekiq_retries_exhausted` с отправкой в Sentry: `sentry-sidekiq` (без `report_after_job_retries`) и так шлёт каждую
  неудачную попытку с `order_id`, блок давал дубль. Номер брони для трассировки есть в логе `dynamics_request` в Elastic.
- Убран повтор при `RecordNotUnique` внутри сервиса: тот же случай закрывают уникальный индекс и `retry: 3` Sidekiq.

Отклонено с обоснованием:

- Узлы без ключа `supplier_order_id` (`important` нативного прохода): в живых ответах пустые поля приходят как `""`
  (`partner_order_id`), то есть ключ присутствует; тот же способ поиска узлов разобрал 55 живых заказов и используется в отчёте
  LT-55968. Это пробел верификации, не подтверждённый дефект.
- Запуск синка по смене `operator_booking_id`, удаление пропавших из ответа услуг, защита от `items` нестандартной формы,
  флаг `@dynamic_booking_sync` после отката транзакции (повторный синк идемпотентен), сообщение кнопки при дедупликации:
  вне согласованного скоупа или без конкретного сценария.

## Состояние

Реализовано, сфокусированные спеки зелёные, ревью-исправления внесены. Review gate на `b4231c265`: PASS (нативный проход без блокирующих
находок, companion по дельте PASS). Принятый компромисс companion: вызов `enqueue_dynamic_booking_sync` стоит после остальных
побочных эффектов `got_back`; если они упадут, синк не поставится, как и остальные эффекты. Остаётся push/PR.
