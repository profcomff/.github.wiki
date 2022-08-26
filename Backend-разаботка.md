Тут еще не готово
----

Как создавать схемы
```
create user srvc_test_marketing_api password '...';
create schema api_marketing authorization srvc_test_marketing_api;
alter user srvc_test_marketing_api set search_path to api_marketing;
```