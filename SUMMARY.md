# Table of contents

* [Api документация](README.md)
  * [Руководство по генерации ключей](readme/rukovodstvo-po-generacii-klyuchei.md)
  * [Пример интеграции на python](readme/primer-integracii-na-python.md)
  * [Примеры интеграции на go](readme/primery-integracii-na-go.md)
* [Создание платежей через API](sozdanie-platezhei-cherez-api/README.md)
  * [POST запросы](sozdanie-platezhei-cherez-api/post-zaprosy/README.md)
    * [Создание платежного ордера](sozdanie-platezhei-cherez-api/post-zaprosy/sozdanie-platezhnogo-ordera.md)
    * [Загрузка чека для ордера](sozdanie-platezhei-cherez-api/post-zaprosy/zagruzka-cheka-dlya-ordera.md)
  * [GET запросы](sozdanie-platezhei-cherez-api/get-zaprosy/README.md)
    * [Получение информации о заказе по callback UUID](sozdanie-platezhei-cherez-api/get-zaprosy/poluchenie-informacii-o-zakaze-po-callback-uuid.md)
    * [Получение ордеров по ID заказа мерчанта](sozdanie-platezhei-cherez-api/get-zaprosy/poluchenie-orderov-po-id-zakaza-merchanta.md)
    * [Получение статистики по ордерам](sozdanie-platezhei-cherez-api/get-zaprosy/poluchenie-statistiki-po-orderam.md)
    * [Получение ордера по ID](sozdanie-platezhei-cherez-api/get-zaprosy/poluchenie-ordera-po-id.md)
    * [Отмена ордера](sozdanie-platezhei-cherez-api/get-zaprosy/otmena-ordera.md)
    * [Подтверждение ордера клиентом](sozdanie-platezhei-cherez-api/get-zaprosy/podtverzhdenie-ordera-klientom.md)
* [Система споров для разрешения разногласий по заказам](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/README.md)
  * [POST запросы](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/post-zaprosy/README.md)
    * [Page 1](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/post-zaprosy/page-1.md)
    * [Page 2](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/post-zaprosy/page-2.md)
  * [GET запросы](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/get-zaprosy/README.md)
    * [Получение списка споров](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/get-zaprosy/poluchenie-spiska-sporov.md)
    * [Получение деталей спора по ID](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/get-zaprosy/poluchenie-detalei-spora-po-id.md)
    * [Получение деталей спора по ID заказа](sistema-sporov-dlya-razresheniya-raznoglasii-po-zakazam/get-zaprosy/poluchenie-detalei-spora-po-id-zakaza.md)

## Reference

* ```yaml
  props:
    models: false
  type: builtin:openapi
  dependencies:
    spec:
      ref:
        kind: openapi
        spec: gitbook-petstore
  ```
