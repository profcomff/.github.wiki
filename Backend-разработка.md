Тут еще не готово
----

Как создавать схемы
```
create user srvc_test_marketing_api password '...';
create schema api_marketing authorization srvc_test_marketing_api;
alter user srvc_test_marketing_api set search_path to api_marketing;
```

Разработка
В нашей команде разработка ведется с использованием python 3.10. Используемые библиотеки: Pydantic, FastAPI, asyncio, SQLAlchemy. 
Все зависимости прописываются в файле requirements.txt без указания версий(для того, чтобы они автоматически скачивали самую новую). Разработческие зависимости можно прописывать в requirements.dev.txt. Там мы точно указываем black(https://pypi.org/project/black/)

Все пароли, Redierct URLs и прочее указываются в .env файле и подгружается в класс Settings. Мы не храним пароли и адреса наших серверов в коде. Установите для этого Pydantic[dotenv].

