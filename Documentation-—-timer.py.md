## class Timer

* Класс описывает проверки для уровня регистрации.

### __init__

* Инициализация класса Timer.

#### Объявление

* `def __init__(self, name: str, file_name: str, logging_level: int, accuracy: int)`

#### Параметры

1. self — представление класса;
2. name — имя, по умолчанию None;
3. file_name — имя файла, по умолчанию None;
4. logging_level — уровень регистрации, по умолчанию None;
5. accuracy — точность, по умолчанию None.

### _check_logging_level

* Проверка уровня регистрации.

#### Объявление

* `def _check_logging_level(self, logging_level_to_check: int)`

#### Параметры

1. self — представление класса;
2. logging_level_to_check — уровень регистрации для проверки.

#### Возвращает

Результат сравнения `logging_level_to_check` с `logging_level` из инициализатора.

***

## class RepeatedTimer(Timer)

* Класс описывает работу таймера.

### __init__

* Инициализация класса RepeatedTimer.

#### Объявление

* `def __init__(self, name: str, file_name: str, logging_level: int, accuracy: int)`

#### Параметры

1. self — представление класса;
2. name — имя, по умолчанию None;
3. file_name — имя файла, по умолчанию None;
4. logging_level — уровень регистрации, по умолчанию None;
5. accuracy — точность, по умолчанию None.

### run

* Запускаем таймер.

#### Объявление

* `def run(self, test_args: tuple, n_times: int)`

#### Параметры

1. self — представление класса;
2. test_args — аргументы для тестирования;
3. n_times — количество запусков таймера.