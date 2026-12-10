# LT-56402: Синхронизация бронирований динамики (booking_info v2) в таблицы по смене статуса заказа

## Summary

Данные бронирования динамики (ответ `POST /dynamics/booker/v2/booking_info`) сохраняем в две типизированные таблицы:
`dynamic_bookings` (бронирование целиком) и `dynamic_booking_components` (одна строка на услугу `services[]`). Обновляем их
без крона: при смене `state` заказа динамики в одно из состояний `booked`, `not_confirmed`, `confirmed`, `documents_sent`,
`canceled`, `annulled`, `got_back` после коммита ставится Sidekiq-воркер, он запрашивает `BookingInfoV2` и делает апсерт.
Данные видны в отдельной админке «Бронирования динамики», кнопка ручного синка есть в `orders/summary` и на странице бронирования. Запись идемпотентная, старые и заменённые компоненты не удаляются.
Номера брони не из формата `[A-Z0-9]{7}` (числовые, 36- и 19-символьные) динамика отвергает как `invalid booking id`, их не
запрашиваем. Туристов, покупателя, `document_link`, `properties`, `metadata` и сырой ответ не сохраняем. Отчёты
(LT-55968), выгрузки в 1С, `supplier_order_data` и бэкфилл в задачу не входят. Контракт: `booking_info_v2.swagger.json`
от динамики (10.12.2026) плюс срез ответов прода по 55 заказам (09.12.2026); ответов от динамики на вопросы по контракту
не будет, принимаем то, что есть.

## Problem

Данные о составе брони динамики сейчас доступны только через снимок `supplier_order_data` в `order_additional_data`
(CSV-строки с русскими ключами, пишутся синком только по броням, созданным вчера и сегодня) или прямым запросом к
динамике на каждое обращение. Снимок устаревает при позднем перебронировании, цена в нём завышена (в «Стоимость для
туриста» попадают отменённые компоненты), а выгрузки и отчёты разбирают его строки регулярками (`PRICE_PATTERN`) в SQL с
тяжёлым CTE. Ни SQL, ни 1С, ни сверки не могут сослаться на статус, цену и курс компонента как на обычные колонки.

## Solution

Отдельный механизм: типизированные таблицы с актуальным составом бронирования и компонентами, обновляемые событием
(смена статуса заказа) и вручную из админки. Потребители смогут делать join по номеру брони, номеру заказа у поставщика,
статусу и ценам. Существующие механизмы продолжают работать как раньше; перевод потребителей на новые таблицы делается
отдельными задачами.

## Current system state

Данные на 10.12.2026.

**Ответ динамики.**
- Клиент `OperatorAPI::Leveltravel::Clients::BookingInfoV2` (`app/apis/operator_api/leveltravel/clients/booking_info_v2.rb`):
  `POST {URL}/dynamics/booker/v2/booking_info`, тело `{booking_id}`. Для заказа вызывается с `booking_id` и `lt_order_id`
  (нужен только для логов). Реквест 20–200 мс.
- Ошибка приходит как HTTP 200 с `exception` в логе, клиент бросает `OperatorAPI::Leveltravel::Client::ApiError`
  (пример: `invalid booking id` у `102509`, `102705`). По типу ошибки постоянную от временной не отличить, ошибка
  `invalid booking id` приходит как `Internal server error (from middleware)`.
- Контракт (swagger): все поля необязательны; суммы `double`; доступ по роли `booker` или `admin` и по IP из allow-list
  (со стендов и локали ручка, скорее всего, недоступна).
- `booking`: `id`, `organization`, `total_price`, `total_supply_price{currency,amount}` (в контракте: себестоимость
  активных услуг без комиссии агента по сохранённым курсам), `created_at`, `tour_agent_order_number` (номер заказа LT),
  `tour_agent_order_created_date`, `tour_agent_order_price{}`, `status`, `customer`, `tourists`, `items[]`, `comments[]`,
  `admin_order_overrides[]`.
- Узлы заказа у поставщика (есть `supplier_order_id` и `services[]`) лежат в пяти местах: `items[].bundle.{accommodation,
  route, insurance}`, `items[].bundle.bundled_route.{forward_flight, backward_flight}`, `items[].bundle.bundled_transfer.
  {forward_transfer, backward_transfer}` (только контракт, в срезе прода трансферов не было), `items[].bundled_route.{...}`
  и `items[].order` вне bundle. Вне bundle лежат заменённые заказы (у перебронированной `YSJLBWW` старые перелёты
  `STATUS_CANCELED`, у `533ZC7W` и `MF3X4Y6` заменённые `items[].order`). Что bundle всегда текущая композиция, подтверждено
  не полностью: у `6T2ECM2` статус bundle `CANCELED`.
- Узел заказа: `id` (uuid), `supplier_order_id`, `partner_order_id` (может быть `""`), `status`, `supplier_id`, `type`
  (`ORDER_TYPE_*`), `conversion_rate`, `sale_price`, `paid_price` (бывает null), `refunded_price` (в срезе всегда null),
  `organization` (строка-название), `payment_deadline` (в срезе не встретился), `supplier_booking_url`.
- Услуга `services[]`: `id` (int), `status`, `sale_price`, `markup_percent`, `included`, `mandatory`, `document_link`,
  `component{type COMPONENT_TYPE_*, supplier_id, organization_id (число: 9, 8, 1), date_from, date_to, price{...},
  properties, metadata, included_components[], booked_properties, ...}`. `component.price`: `conversion_rate`, `supply_price`,
  `supply_price_without_commission`, `initial_supply_price_without_commission`, `supply_price_with_commission`,
  `minimum_retail_price` (в срезе всегда null). У одного заказа бывает несколько услуг разных типов (`6T2ECM2`:
  проживание, страховка, трансфер, допуслуга), поэтому зерно — услуга.
- Значения: типы заказа (контракт) `ACCOMMODATION, ROUTE, TRANSFER, INSURANCE, INSURANCE_CANCEL, ONE_WAY_FLIGHT,
  CUSTOM_SERVICE, INSURANCE_FLIGHT_DELAY`; типы компонента `ACCOMMODATION, ROUTE, TRANSFER, CUSTOM_SERVICE, INSURANCE,
  INSURANCE_CANCEL, HOTEL_TRANSFER, ONE_WAY_FLIGHT, LUGGAGE, EXTRA_SERVICE, INSURANCE_FLIGHT_DELAY`; 17 статусов, в срезе
  встретились `DOC_READY, CANCELED, FAILED, BOOKED, CREATED, CONFIRMED`; валюты в срезе `RUB, USD, EUR`, у
  `initial_supply_price_without_commission` бывает пустая валюта при сумме 0.
- Расхождение контракта с боем: в swagger `organization` и `organization_id` это enum `dtoOrganization` без числовых
  значений, а ответ отдаёт название юрлица строкой (бронь, заказ) и число (компонент).

**Заказ.**
- `Order` (`app/models/order.rb`) AASM по колонке `state`; события и целевые состояния: `submit_booking`,
  `reconfirm_for_hotel_change` → `booked`; `mark_not_confirmed` → `not_confirmed`; `confirm` → `confirmed`;
  `send_documents` → `documents_sent`; `cancel`, `cancel_by_client` → `canceled`; `annul` → `annulled`;
  `mark_got_back` → `got_back`.
- Образец хука «после смены, вне транзакции»: снимок поставщика LT-54873 (`after_update :remember_supplier_snapshot_change`,
  `after_update_commit :enqueue_supplier_snapshot_on_change`, `enqueue_supplier_snapshot`, `app/models/order.rb` около
  строк 449–452 и 4832–4846; воркер `OrderSupplierSnapshotWorker`). Комментарий в модели: в `after_commit` виден только
  последний `save` транзакции, а `update_tasks` в `after_commit` событий делает ещё сохранение, поэтому смену запоминаем
  в `after_update`. Ошибка постановки в очередь идёт в Sentry и заказ не ломает.
- `Operator::DYNAMIC_IDS` = `[DYNAMIC_ID (78), VERSAL_ID (104)]`, `Operator#is_dynamic?` (`app/models/operator.rb`). У
  Versal 7 заказов с номерами того же 7-символьного вида, последний 26.10.2026.
- Формат `orders.operator_booking_id` (Replica, 10.12.2026): 7 символов `[A-Z0-9]` у ~209 тыс. заказов; числовые 5, 6, 8 и 12
  цифр (~75 заказов, последний 19.10.2026), 36-символьные (9), 19-символьный (1). У заказов в `paid` номера ещё нет.

**Админка.** Легаси-страница заказа `orders/show` (`app/admin/orders.rb`) для `Operator::DYNAMIC_IDS` показывает панель «Копоненты динамики» с
кнопкой «загрузить компоненты» (`member_action :load_dynamic_components`), которая читает BookingInfo v1.

**Существующий разбор v2.** `DynamicPackagesReports::Booking` / `BookingSource` (LT-55968, влит) разбирает тот же ответ
для отчётов: рекурсивный поиск узлов по `supplier_order_id` и `services[]`, цена без комиссии
(`supply_price_without_commission`, иначе `supply_price`), строгий разбор чисел. Эти классы не меняем.

**Воркеры.** Sidekiq в `app/workers/`, не ActiveJob (`.agents/docs/architecture.md`). Блокировки по аргументам: `lock:
:until_and_while_executing` (`ExplorePagesWorker`).

## Scenarios

1. Динамический заказ (оператор из `Operator::DYNAMIC_IDS`, `operator_booking_id` вида `[A-Z0-9]{7}`) переходит в `booked`,
   `not_confirmed`, `confirmed`, `documents_sent`, `canceled`, `annulled` или `got_back` любым событием: после коммита в
   очередь ставится ровно один синк по заказу; после него есть строка в `dynamic_bookings` и строки компонентов.
2. Смена `state` вместе с дополнительными сохранениями заказа в той же транзакции (как в `update_tasks`) даёт одну
   постановку, а не ноль и не две.
3. Заказ другого оператора, заказ без `operator_booking_id` и заказ с номером не вида `[A-Z0-9]{7}` не ставятся в
   очередь; динамика не вызывается; если воркер всё же запущен (ручной вызов), он выходит без запроса и без ошибки.
4. Переходы в состояния вне списка (`approved`, `paid`, `flight_confirmed`, `hotel_confirmed`, `on_trip` и другие) синк не
   запускают.
5. Ошибка постановки в очередь уходит в Sentry и не мешает смене статуса заказа.
6. Свежая бронь с одним bundle (проживание, перелёт, страховка): одна строка брони и по строке на каждую услугу с
   `placement = bundle`; номера заказов у поставщика, партнёрские номера, статусы, `supplier_id`, типы, цены и курсы
   записаны.
7. Перебронированная бронь: заказы вне bundle (`items[].order`, `items[].bundled_route`) записаны с `placement =
   standalone`, текущего bundle с `bundle`; заменённые отменённые компоненты сохранены.
8. Заказы во всех пяти местах ответа, включая `bundle.bundled_transfer`, попадают в таблицу.
9. Один заказ у поставщика с несколькими услугами разных типов даёт строку на каждую услугу; цены заказа повторяются в
   этих строках.
10. Повторный синк той же брони обновляет существующие строки (ключ: бронь + `service.id`), не создаёт дублей и меняет
    `synced_at`.
11. Компонент, которого нет в новом ответе (заменён при перебронировании), остаётся в таблице с прежними данными и прежним
    `synced_at`.
12. Бронь, у которой часть услуг `FAILED`, а часть `BOOKED` (`9LBGH3J`), записывается как есть: статусы не выводятся друг из
    друга.
13. Цены: суммы приходят числами (`double`) и сохраняются как `decimal`; `paid_price` и `refunded_price` null дают NULL;
    пустая валюта у `initial_supply_price_without_commission` с нулевой суммой даёт NULL; пустой `partner_order_id`
    даёт NULL.
14. Пустые и неожиданные значения (нет `services`, нет `price`, неизвестный тип или статус, нечисловая сумма) не роняют синк:
    колонка остаётся NULL, остальные записываются.
15. Динамика вернула ошибку или пустой ответ: в таблицах ничего не меняется, воркер повторяется ограниченное число раз, после
    исчерпания попыток ошибка уходит в Sentry с номером заказа и брони.
16. Два синка одной брони подряд или одновременно (событие плюс ручная кнопка) не дают дублей и не теряют последнее состояние.
17. Менеджер в `orders/summary` динамического заказа с валидным номером брони (или на странице самой брони, если бронь
    ещё актуальна для заказа) нажимает «синхронизировать с динамикой»: синк ставится в очередь, возврат на ту же страницу с
    сообщением; в `summary` видны номер брони со ссылкой и время последней синхронизации.
18. `order_id` брони берётся из `tour_agent_order_number`; если он пуст или не число, подставляется заказ, по которому
    запущен синк.

## Implementation decisions

**Таблицы** (string-колонки для статусов и типов, без enum в БД; миграция по `leveltravel-migrations`, `db/schema.rb`
правится вручную по правилу проекта):

`dynamic_bookings`
- `booking_id` string(64) NOT NULL, уникальный индекс;
- `order_id` bigint, индекс (не уникальный: у заказа с перебронированием может быть несколько броней);
- `organization` string (название юрлица как пришло);
- `status` string;
- `total_price` decimal(14,2);
- `total_supply_price` decimal(14,2) и `total_supply_currency` string;
- `tour_agent_order_price` decimal(14,2) и `tour_agent_order_currency` string;
- `booked_at` datetime (`created_at` динамики, UTC), `order_created_on` date;
- `synced_at` datetime NOT NULL, `created_at`, `updated_at`.

`dynamic_booking_components` (одна строка на услугу)
- `dynamic_booking_id` bigint NOT NULL (без внешнего ключа: в проекте их не используют), `service_id` bigint NOT NULL; уникальный индекс по паре;
- `placement` string (`bundle` или `standalone`), `bundle_id` string, `bundle_status` string;
- `order_node_id` string (uuid узла заказа);
- `order_type` string (`ORDER_TYPE_*`), `component_type` string (`COMPONENT_TYPE_*`);
- `supplier_id` integer, `organization_id` integer;
- `supplier_order_id` string, `partner_order_id` string (пустая строка хранится как NULL); индекс по `supplier_order_id`;
- `order_status` string, `status` string;
- `date_from`, `date_to` date;
- `included`, `mandatory` boolean;
- цены услуги: `sale_price` decimal(14,2), `sale_currency` string, `markup_percent` decimal(8,3);
- цены поставщика: `supply_price`, `supply_price_without_commission`, `initial_supply_price_without_commission`,
  `supply_price_with_commission` (decimal(14,2)) и одна `supply_currency` (берётся из `supply_price`; пустая валюта означает
  NULL для суммы), `conversion_rate` decimal(14,6) (из `component.price`, без него из заказа);
- цены заказа (повторяются по строкам одного заказа, не суммировать): `order_sale_price`, `order_paid_price`,
  `order_refunded_price` decimal(14,2) и `order_currency` string; `payment_deadline` datetime;
- `synced_at` datetime NOT NULL, `created_at`, `updated_at`.

`minimum_retail_price` не хранится (всегда null). Название и контрагента поставщика при чтении определяют по
`ExternalDynamicMatching` по `supplier_id`, в таблицу не копируются (сопоставление зависит от даты создания заказа).

**Модели.** `DynamicBooking` (has_many компонентов) и `DynamicBookingComponent`. Имена с «Booking» осознанно: это термин
динамики (`booking_id` в контракте), не синоним `Order` или `Package`; термин добавляется в `CONTEXT.md` (по правилам
`domain-modeling`), с пометкой, чем он отличается от Order. Для новых моделей и колонок черновые переводы в `ru.yml`
(`activerecord.models`, `activerecord.attributes`), фабрики для спеков.

**Сервис синка** (в `app/services/`, namespace по бизнес-имени, например `DynamicBookings`):
- вход: заказ; проверки: оператор из `Operator::DYNAMIC_IDS`, номер брони вида `[A-Z0-9]{7}`, иначе выход без вызова;
- запрос `BookingInfoV2`; пустой `booking` не меняет данные;
- разбор: свой парсер (не меняя `DynamicPackagesReports::*`); узел заказа определяется рекурсивно по `supplier_order_id` и
  `services[]`; `placement` определяется по верхнему элементу `items[]` (`bundle` даёт `bundle`, `order` и `bundled_route`
  вне bundle дают `standalone`); числа разбираются строго, как в существующем парсере;
- запись в одной транзакции: апсерт брони по `booking_id`, апсерт компонентов по паре `(dynamic_booking_id, service_id)`
  (MySQL `ON DUPLICATE KEY UPDATE`); ничего не удаляется; у каждой записанной строки `synced_at` текущее;
- не сохраняется: `tourists`, `customer`, `document_link`, `properties`, `metadata`, `booked_properties`,
  `included_components`, `admin_order_overrides`, `comments`, сырой ответ.

**Хук на `Order`.** Как у снимка поставщика: `after_update` запоминает смену `state` в целевое состояние, если оператор
пакета динамический; `after_update_commit` ставит воркер; ошибка постановки идёт в Sentry. На AASM-события хуки не
вешаем. Список целевых состояний выносится в константу. Условие «валидный номер брони» проверяется на постановке (дешёвая
проверка без запроса к динамике) и повторно в сервисе.

**Воркер** `DynamicBookingSyncWorker` (Sidekiq, очередь `low`): `perform(order_id)`, находит заказ, зовёт сервис. Лимит
повторов небольшой (например 3) для временных ошибок динамики; после исчерпания в Sentry с `order_id` и `booking_id`. Не
более одного синка на заказ одновременно, но событие, пришедшее во время выполнения, не теряется (блокировка по `order_id`,
как у `ExplorePagesWorker`: `until_and_while_executing`).

**Админка.** `orders/show` не меняется (легаси). Актуальная страница заказа `orders/summary`: панель «Бронирование динамики»
(номер брони со ссылкой, время последней синхронизации, кнопка), видна только при валидном номере брони. Отдельный ресурс
ActiveAdmin `DynamicBooking` в меню «Бухгалтерия» (права `admin_operator_operations`, как у «Отчётов Динамических пакетов»):
index с фильтрами (номер брони, заказ, организация, статус, номер заказа у поставщика, период синка), show с полями брони и
таблицей компонентов (номер услуги ведёт на её страницу; поставщик выводится названием из `ExternalDynamicMatching` и ссылкой на
наш оператор, без копирования в таблицу), только чтение. Скрытый от меню ресурс `DynamicBookingComponent` (только show) показывает
все сохранённые поля услуги по группам: услуга, размещение, заказ у поставщика, цены услуги. Кнопка на странице брони видна, только если номер брони совпадает с текущим номером
заказа (замененную бронь обновить нельзя). Обе кнопки постят в `member_action :sync_dynamic_booking` заказа, который
возвращает на страницу, откуда нажали. Блоки ActiveAdmin в порядке из `.agents/docs/rails-conventions.md`.

**Не меняется.** Отчёты Динамических пакетов, выгрузки в 1С, `supplier_order_data`, `OrderSyncWorker` и прочие
потребители. Маршруты PAPI не затрагиваются, документация PAPI не нужна.

## Testing decisions

Хороший тест проверяет внешнее поведение: какие строки лежат в таблицах после синка и ставится ли воркер после смены
статуса. Реализацию (порядок запросов, внутренние методы парсера) не фиксируем. Спеки на английском (`describe`,
`context`, `it`). Админка и rake-задачи спеками не покрываются.

**Шов 1: сервис синка** (выше всего по поведению; `BookingInfoV2` застабливается). Фикстуры из JSON по реальным
ответам: свежая бронь (по `E2TKSTT`, без персональных данных: туристов, `customer` и подписанные ссылки заменить или убрать),
перебронированная (по `YSJLBWW` и `533ZC7W` по структуре из среза, полного реального ответа перебронированной брони у нас
нет), бронь с несколькими услугами в одном заказе, трансфер (по контракту), частичный отказ (`9LBGH3J`), ошибка
динамики, невалидный формат номера. Проверяются сценарии 3, 6–15 и 18.

**Шов 2: колбэк `Order`** (поведение модели): сценарии 1, 2, 4 и 5. По переходам через события AASM (`confirm!`,
`cancel!` и т. д.), с заказом динамического и нединамического оператора; проверяется постановка воркера (`have_enqueued_sidekiq_job`
или принятый в проекте способ) и устойчивость к ошибке постановки.

**Воркер.** Короткий спек: исчерпание повторов отправляет ошибку в Sentry, отсутствующий заказ не падает. Сценарий 16
(гонка) проверяется на сервисе повторным вызовом (идемпотентность); настоящую гонку проверять не нужно.

Прецеденты: `spec/workers/order_supplier_snapshot_worker_spec.rb`, `spec/services/order_suppliers_spec.rb` (хук на
`Order` и воркер того же вида), `spec/workers/dynamic_packages_report_worker_spec.rb` (стиль спека воркера), спеки
`spec/services/dynamic_packages_reports/*` (разбор ответа v2).

## Out of scope

- Бэкфилл существующих заказов (отдельная одноразовая задача): до него таблицы заполнены только заказами с событием после
  релиза.
- Перевод отчётов Динамических пакетов, выгрузок в 1С, отчёта потерянных компонентов и других потребителей на новые
  таблицы; замена или удаление `supplier_order_data`.
- Определение «активного» компонента и набора статусов: таблицы хранят статус как есть; `INACTIVE_COMPONENT_STATUSES`
  (включает `STATUS_ERROR`, которого нет в контракте, и не включает `REFUNDED`, `DISCARDED`, `PAYMENT_FAILED`,
  `PRICE_FAILED`) здесь не пересматривается.
- Крон и периодический опрос, вебхук от динамики, отслеживание исчезновения компонентов (кроме `synced_at` у строки).
- Хранение туристов, покупателя, документов, `properties`, `metadata`, `booked_properties`, `included_components`,
  `admin_order_overrides`, сырого ответа.
- Эндпоинты и документация PAPI.

## Further notes

- Вопросы к динамике остались без ответа и принимаются как есть: есть ли у `included_components[]` собственные цены, не
  входящие в цену родителя; заполнены ли `price.paid_price` и `price.refunded_price` у компонента (если да, order-колонки
  стали бы лишними); соотношение `booked_properties.supplier_order_id` с номером заказа; числа в `organization_id` и их
  смысл; формат и появление `payment_deadline`. Колонки под сомнительные данные nullable, разбор защитный.
- Ограничения среза: нет полного ответа перебронированной брони (`items` > 2 не встречалось), нет примера трансфера и
  непустого `refunded_price`; считаем, что валюты цен продажи и оплаты в ответе совпадают (во всех 55 заказах RUB), и
  храним одну `order_currency` по `sale_price` заказа.
- Риск порядка событий: если отмена или подтверждение в динамике происходит позже смены `state` заказа, синк прочитает
  прежнее состояние. Запасной вариант: кнопка ручного синка и следующее событие заказа.
- Синк сработает только на проде (allow-list по IP, роль `booker` или `admin`); на стендах и локали ручка может отвечать
  401 или 403, воркер в этом случае исчерпает повторы.
- `total_supply_price` по контракту считается только по активным услугам и без комиссии; в таблицу сохраняется как пришло.
- Задача в Tracker: LT-56402. Её описание обновить: `Operator::DYNAMIC_IDS` вместо `DYNAMIC_ID`, пятое место
  `bundled_transfer`, колонки `payment_deadline` и `bundle_status`, хук по смене `state` вместо `after_commit` AASM-событий.
