> **«Кто владеет информацией, тот владеет миром.»**
> *Натан Майер Ротшильд, 18 июня 1815 года*

## Инструменты
Хранилища данных состоят из двух важных элементов: базы данных и ETL инструмента. База данных, как логично предположить, хранит в себе объемы данных, а ETL инструмент (от англ. Extract, Transform, Load) – это способ управления потоками этих данных. В качестве системы управления базой данных (СУБД) мы используем Postgres, в качестве ETL инструмента – Airflow. Оба инструмента зарекомендовали себя как отличные решения интерпрайз уровня и более чем подходят для студенческих проектов по пропускной способности.

*Для доступа к инструментам в продакшине обратитесь в [чат ИТ клуба физфака](https://t.me/+eIMtCymYDepmN2Ey)*

## Среда разработки
Чтобы разрабатывать и тестировать таски лучше всего развернуть окружение у себя на компьютере. Самый простой способ развертывания среды – это получить доступ к аккаунту в дев среде базы данных и установить airflow на свой компьютер как библиотеку Python.


### Установка в python virtual environment

Вообще это дополненный пересказ официальной инструкции https://airflow.apache.org/docs/apache-airflow/stable/start.html

<--- **Этот способ не работает в Winfows =(** --->

0. Получите доступ к разработческой базе данных. Запросить доступ можно в [чате ИТ клуба физфака](https://t.me/+eIMtCymYDepmN2Ey).
1. Установите Python 3.10. https://www.python.org/downloads/release/python-3109/
2. Создайте папку в удобном расположении. Например папку `physdatawork` на рабочем столе.
3. Откройте терминал и перейдите в эту папку. Обычно это делается командой `cd ~/Desktop/physdatawork`.
4. Создайте новое виртуальное окружение Python. Обычно хотя бы одна из этих команд работает:
   - `python3.10 -m venv venv`
   - `python3 -m venv venv`
   - `python -m venv venv`
5. Активируйте виртуальное окружение.
   - На mac/linux: `source ./venv/bin/activate`
   - На windows: `./venv/Scripts/activate`
6. Установите библиотеки, которые необходимы: `pip install requests pandas beautifulsoup4 gunicorn cryptography celery flower psycopg2_binary apache-airflow apache-airflow-providers-common-sql apache-airflow-providers-postgres`. Подробнее про список
    - `apache-airflow` – ETL менеджер. К нему несколько плагинов для работы с SQL и с Postgres
    - `psycopg2` – работа с базой данных
    - `requests` – работа с HTTP запросами
    - `beautifulsoup4` – работа с HTML, используется для парсинга
    - `pandas` – работа с табличными данными
    - `celery` и `flower` – что-то для исполнения тасков по расписанию
    - `cryptography` – шифрование очев
    - `gunicorn` – веб сервер, чтобы airflow запустить
7. Теперь можно запустить Airflow командой `AIRFLOW_HOME=~/Desktop/physdatawork/airflow airflow standalone`. Вы восхотительны, откройте в браузере ссылку [localhost:8080](http://localhost:8080). Данные для входа в консоли. После входа увидите много стандартных ДАГов.
8. В папке `~/Desktop/physdatawork/airflow` создайте папку `dags` (а если она есть, удалите ее и создайте заново, чтоб удалить весь дефолтный трэш). Перейдите туда с помощью консоли и склонируйте [репозиторий с существующими ДАГами](https://github.com/profcomff/dwh-pipelines) (от англ. DAG, directed acyclic graph). `git clone https://github.com/profcomff/dwh-pipelines.git`. Через какое-то время в браузере появятся новые даги.
9. Еще нужно сделать подключение к БД, чтобы тестировать работу. Перейдите в вкладку Admin -> Connections, создайте новое подключение по данным, полученным в пункте 1.

### Запуск в python virtual environment
Чтобы повторно запустить нужно проделать следующие шаги:
1. Открыть консоль и перейти в папку с проектом. `cd ~/Desktop/physdatawork`.
2. Активировать виртуальное окружение.
   - На mac/linux: `source ./venv/bin/activate`
   - На windows: `./venv/Scripts/activate`
3. Запустить Airflow `AIRFLOW_HOME=~/Desktop/physdatawork/airflow airflow standalone`
4. Вы восхотительны, откройте в браузере ссылку [localhost:8080](http://localhost:8080)

## Основы
### Пользовательский интерфейс
- На первой вкладке видно графы для работы с данными. Там будут и ваши, и не ваши. Слева есть выключатель, чтоб они не запускались без вашего ведома
    <img width="1008" alt="image" src="https://user-images.githubusercontent.com/5656720/216795281-0902b63b-7ece-4c9e-8e0e-e2448ff96936.png">
- На второй вкладке карта данных. Видно процессы и в какие таблицы в БД они пишут данные. [Вот пример, как добавить процессу инпуты и аутпуты](https://github.com/profcomff/dwh-pipelines/blob/20d6b89c3cc0a7b1b968fe6e9b231d34779f537f/timetable/parse.py#L15).
    <img width="1214" alt="image" src="https://user-images.githubusercontent.com/5656720/216795358-a3294890-59db-4567-ba72-72057b6021fe.png">
- Admin -> Variables. Переменные и пароли, чтоб не писать их в коде. [Пример использования](https://github.com/profcomff/dwh-pipelines/blob/20d6b89c3cc0a7b1b968fe6e9b231d34779f537f/timetable/fetch.py#L185).
    <img width="1214" alt="image" src="https://user-images.githubusercontent.com/5656720/216795367-3648fafd-d00e-4a44-a784-41f831447a4f.png">
- Admin -> Connections. Чтобы создавать подключения к источникам данных. Идейно почти то же самое, что и переменные. Например к БД. [Пример](https://github.com/profcomff/dwh-pipelines/blob/20d6b89c3cc0a7b1b968fe6e9b231d34779f537f/timetable/fetch.py#L138).
- Docs. Это место, куда идти, если что-то непонятно. Ну и если не помогло, то в чат клуба.

### Написание ДАГов и тасков в ДАГах
В лоб ДАГ из одного таска, который выводит в консоль значение переменной
```python
import logging
from airflow.decorators import dag, task
from airflow.models import Variable

@task()
def print_task():
    my_var = str(Variable.get("VARIABLE_NAME"))
    logging.info(my_var)

@dag(
    schedule='0 */12 * * *',  # Выполнять каждые 12 часов
    tags=["infra"],  # Теги для интерфейса
    default_args={
        "owner": "infra",  # Владелец для интерфейса. Тут пишите свой аккаунт GitHub, чтоб было понятно, кому писать
    }
)
def print_dag():
    print_task()

print_dag()  # Генерация дага. Без этой строки он не появится в Интерфейсе
```

ДАГ из двух тасков: первый получает значение переменной из Airflow, а второй выводит значение в консоль
```python
import logging
from airflow.decorators import dag, task
from airflow.models import Variable

@task()
def get_task():
    return str(Variable.get("VARIABLE_NAME"))

@task()
def print_task(my_var):
    logging.info(my_var)

@dag(
    schedule='0 */12 * * *',  # Выполнять каждые 12 часов
    tags=["infra"],  # Теги для интерфейса
    default_args={
        "owner": "infra",  # Владелец для интерфейса. Тут пишите свой аккаунт GitHub, чтоб было понятно, кому писать
    }
)
def print_dag():
    res = get_task()
    print_task(res)

print_dag()  # Генерация дага. Без этой строки он не появится в Интерфейсе
```

### Использование датасетов
Допустим, у вас есть ДАГ, в котором есть таск, у которого как выход указан датасет. Ну например [такой](https://github.com/profcomff/dwh-pipelines/blob/main/union_members/fetch.py#L25). Теперь, если вы укажете как schedule массив датасетов, то даг будет активироваться не по расписанию, а когда все эти датасеты будут успешно загружены. 

```python
@dag(
    schedule=[Dataset("STG_UNION_MEMBER.union_member")],  # Выполнять каждые 12 часов
    ...
)
def some_dag():
    ...
```


## Литература
[1] DMBoK – DAMA Data Management Body of Knowledge (600+ страниц структурированной информации по управлению данными)
