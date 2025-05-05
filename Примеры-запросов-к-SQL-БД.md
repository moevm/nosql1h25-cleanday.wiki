### Регистрация нового пользователя

##### Получение пользователя по логину

```sql
SELECT *
FROM User
WHERE login = @login;
```

##### Создание пользователя

```sql
INSERT INTO User (first_name, last_name, email, sex, login, password, about_me, city_id)
VALUES ('Иван', 'Иванов', 'jane@example.com', 'male', 'ivan', 'hash', 'Обо мне', @city_id);
```

##### Получение городов по имени

```sql
SELECT *
FROM City
WHERE LOWER(name) LIKE LOWER(CONCAT('%', @name, '%'));
```

##### Добавление города к пользователю

```sql
UPDATE User
SET city_id = @city_id
WHERE user_id = @user_id;
```

##### Добавление аватара пользователя

```sql
-- Шаг 1: Вставка изображения
INSERT INTO Image (description, photo)
VALUES ('avatar', @file);

-- Шаг 2: Связь пользователя с изображением
INSERT INTO User_Image (user_id, image_id)
VALUES (@user_id, @new_image_id);
```

- Запросов: **6**
- Задействованные коллекции: `User`, `City`, `Image`, `User_Image`
- Примечание: между запросами необходимо сохранение новых id или использование вложенных запросов

---

### Авторизация пользователя

См выше:

- [Получение пользователя по логину](#Получение-пользователя-по-логину)

- Запросов: **1**
- Задействованные коллекции: `User`

---

### Просмотр информации о своём профиле

##### Получение пользователя по id

```sql
SELECT *
FROM User
WHERE user_id = @id;
```

##### Получение города пользователя по его id

```sql
SELECT c.*
FROM City c
JOIN User u ON c.city_id = u.city_id
WHERE u.user_id = @id;
```

- Запросов: **2 + 1 вложенный**
- Задействованные коллекции: `User`, `City`

---

### Обновление данных пользователя

См выше:

- [Получение городов по имени](#Получение-городов-по-имени)
- [Добавление города к пользователю](#Добавление-города-к-пользователю)

##### Изменение данных пользователя по его id

```sql
UPDATE User
SET first_name = @first_name
    last_name = @last_name
    middle_name = @middle_name
    sex = @sex
    password = @password
    about_me = @about_me
    score = @score
    level = @level
    city_id = @city_id
WHERE user_id = @id;
-- Примечание: поля для обновления зависят от передаваемых параметров
```

##### Удаление связи города с пользователем по id

```sql
UPDATE User
SET city_id = NULL
WHERE user_id = @user_id;
```

##### Обновление аватара пользователя

```sql
UPDATE Image
SET photo = @file
WHERE image_id = (SELECT image_id FROM User_Image WHERE user_id = @user_id LIMIT 1);
```

- Запросов: **3 + 1 вложенный**
- Задействованные коллекции: `User`, `City`, `Image`, `User_Image`

---

### Просмотр всех пользователей

См. выше:

- [Получение города пользователя по его id](#Получение-города-пользователя-по-его-id)

##### Получение пользователей с пагинацией

```sql
SELECT *
FROM User
ORDER BY user_id
LIMIT @count OFFSET @offset;
```

- Запросов: **2**
- Задействованные коллекции: `User`, `City`
- Замечание: важно отсортировать результат запроса для корректной пагинации

---

### Поиск пользователей по совпадению

##### Получение пользователей с фильтрацией по атрибутам

```sql
SELECT *
FROM User
WHERE LOWER(first_name) LIKE LOWER(CONCAT('%', @first_name_filter, '%'))
  AND LOWER(email) LIKE LOWER(CONCAT('%', @email_filter, '%')) -- Условия добавляются через AND для других полей из @filter_params
ORDER BY user_id
LIMIT @limit OFFSET @offset;
```

- Запросов: **2**
- Задействованные коллекции: `User`, `City`
- Замечания:
    - важно отсортировать результат запроса для корректной пагинации
    - запрос должен строиться динамически в зависимости от искомых параметров

---

### Сложный поиск пользователей по атрибутам

См. выше:

- [Получение пользователей с фильтрацией по атрибутам](#Получение-пользователей-с-фильтрацией-по-атрибутам)

- Запросов: **2**
- Задействованные коллекции: `User`, `City`

---

### Фильтрация пользователей по атрибуту

##### Получение пользователей с сортировкой

```sql
SELECT *
FROM User
ORDER BY first_name ASC
LIMIT @count OFFSET @offset;
```

**Прим.**  Другие условия сортировки строятся похожим образом.

- Запросов: **2**
- Задействованные коллекции: `User`, `City`

---

### Просмотр информации о пользователе

См выше:

- [Получение пользователя по id](#Получение-пользователя-по-id)
- [Получение города пользователя по его id](#Получение-города-пользователя-по-его-id)

- Запросов: **2**
- Задействованные коллекции: `User`, `City`

---

### Просмотр списка субботников, в которых участвовал пользователь

##### Получение субботников пользователя

```sql
SELECT cd.*
FROM CleanDay cd
JOIN Participation p ON cd.cleanday_id = p.cleanday_id
WHERE p.user_id = @id;
```

- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`, `CleanDay`

---

### Просмотр списка субботников, которые организовал пользователь

##### Получение организованных пользователем субботников

```sql
SELECT cd.*
FROM CleanDay cd
JOIN Participation p ON cd.cleanday_id = p.cleanday_id
WHERE p.user_id = @id AND p.type = 'organiser';
```

- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`, `CleanDay`

---

### Просмотр всех субботников

##### Получение субботников с пагинацией

```sql
SELECT *
FROM CleanDay
ORDER BY cleanday_id
LIMIT @count OFFSET @offset;
```

##### Получение города, в котором проходит субботник, по его id

```sql
SELECT c.*
FROM City c
JOIN CleanDay cd ON c.city_id = cd.city_id
WHERE cd.cleanday_id = @id;
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`
- Замечание: важно отсортировать результат запроса для корректной пагинации

---

### Поиск субботников по совпадению

##### Получение субботников с фильтрацией по атрибутам

```sql
SELECT *
FROM CleanDay
WHERE LOWER(name) LIKE LOWER(CONCAT('%', @name_filter, '%'))
  AND status = @status_filter -- Условия добавляются через AND для других полей из @filter_params
ORDER BY cleanday_id
LIMIT @limit OFFSET @offset;
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`
- Замечания:
    - важно отсортировать результат запроса для корректной пагинации
    - запрос должен строиться динамически в зависимости от искомых параметров

---

### Сложный поиск субботников по атрибутам

См. выше:

- [Получение субботников с фильтрацией по атрибутам](#Получение-субботников-с-фильтрацией-по-атрибутам)

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`

---

### Фильтрация субботников с помощью чекбокса "Предстоящие субботники"

Аналогично предыдущему, отличие в условии фильтрации.

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`

---

### Фильтрация субботников с помощью чекбокса "С моим участием"

См. выше:

- [Получение субботников пользователя](#Получение-субботников-пользователя)

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `User`

---

### Просмотр информации о субботнике

См выше:

- [Получение города, в котором проходит субботник по его id](#Получение-города,-в-котором-проходит-субботник,-по-его-id)

##### Получение субботника по id

```sql
SELECT *
FROM CleanDay
WHERE cleanday_id = @id;
```

##### Получение локации субботника по его id

```sql
SELECT l.*
FROM Location l
JOIN CleanDay cd ON l.location_id = cd.location_id
WHERE cd.cleanday_id = @id;
```

##### Получение фото субботника по его id

```sql
SELECT i.*
FROM Image i
JOIN CleanDay_Image cdi ON i.image_id = cdi.image_id
WHERE cdi.cleanday_id = @id;
```

- Запросов: **3**
- Задействованные коллекции: `CleanDay`, `City`, `Location`, `CleanDay_Image`

---

### Просмотр списка всех участников субботника

##### Получение всех участников субботника

```sql
SELECT u.*
FROM User u
JOIN Participation p ON u.user_id = p.user_id
WHERE p.cleanday_id = @id;
```

- Запросов: **1**
- Задействованные коллекции: `Participation`, `User`

---

### Просмотр списка участников субботника, подходящих под определенное условие

##### Получение всех участников субботника с условием

```sql
SELECT u.*
FROM User u
JOIN Participation p ON u.user_id = p.user_id
WHERE p.cleanday_id = @id AND u.first_name = 'Олег';
```

**Прим.** Условие фильтрации в реальных запросах может варьироваться

- Запросов: **1**
- Задействованные коллекции: `Participation`, `User`

---

### Просмотр списка участников субботника с определенным статусом участия

##### Получение всех участников субботника с определённым статусом участия

```sql
SELECT u.*
FROM User u
JOIN Participation p ON u.user_id = p.user_id
WHERE p.cleanday_id = @id AND p.type = @type;
```

- Запросов: **1**
- Задействованные коллекции: `Participation`, `User`

---

##### Получение участников, не пришедших на субботник

```sql
SELECT DISTINCT u.*
FROM User u
JOIN Participation p ON u.user_id = p.user_id
WHERE p.type = 'Точно пойду'
  AND p.real_presence = false;
```

- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`

---

### Просмотр истории активности участников субботника

##### Получение логов активности субботника

```sql
SELECT
    l.*, -- Все поля из Log
    u.user_id, u.first_name, u.last_name, -- Выборочные поля пользователя
    c.comment_id, c.text, c.time -- Выборочные поля комментария
FROM
    Log l
LEFT JOIN
    User u ON l.user_id = u.user_id -- LEFT JOIN если пользователь может быть не указан
LEFT JOIN
    Comment c ON l.comment_id = c.comment_id -- LEFT JOIN если комментарий может быть не указан
WHERE
    l.cleanday_id = @id
ORDER BY l.timestamp DESC;
```

- Запросов: **1**
- Задействованные коллекции: `Log`, `User`, `Comment`

---

### Участие в субботнике

##### Добавление участия пользователя с типом

```sql
INSERT INTO Participation (user_id, cleanday_id, type, stat)
VALUES (@user_id, @cleanday_id, @participation_type, 0);
```

- Запросов: **3**
- Задействованные коллекции: `Participation`

---

### Изменить участие в субботнике

##### Обновление участия пользователя

```sql
UPDATE Participation
SET type = @participation_type
WHERE user_id = @user_id AND cleanday_id = @cleanday_id;
```

- Запросов: **1**
- Задействованные коллекции: `Participation`

---

### Добавление комментария

##### Добавления комментария пользователя в субботнике

```sql
-- Шаг 1: Нахождение ID участия (Participation)
SELECT participation_id
FROM Participation
WHERE user_id = @user_id AND cleanday_id = @cleanday_id;

-- Шаг 2: Вставка сам комментарий
INSERT INTO Comment (text, time)
VALUES (@text, @time);

-- Шаг 3: Связывание участия и комментария
INSERT INTO Participation_Comment (participation_id, comment_id)
VALUES (@p_id, @new_comment_id);
```

- Запросов: **3**
- Задействованные коллекции: `Participation`, `Comment`, `Participation_Comment`

---

### Просмотр всех организованных пользователем субботников

См. выше:

- [Получение организованных пользователем субботников](#Получение-организованных-пользователем-субботников)

---

### Организация нового субботника

Cм. выше:

- [Получение городов по имени](#Получение-городов-по-имени)

##### Создание нового субботника

```sql
-- Шаг 1: Вставка записи о субботнике
INSERT INTO CleanDay (name, begin_date, end_date, organization, area, status, tags, recommended_count, description, location_id, city_id)
VALUES (@name, @begin_date, @end_date, @organization, @area, @status, @tags, @recommended_count, @description, @location_id, @city_id);

-- Шаг 2: Регистрация организатора как участника
INSERT INTO Participation (user_id, cleanday_id, type, stat)
VALUES (@user_id, @new_cleanday_id, 'organiser', 0); -- @new_cleanday_id получен на шаге 1
```

##### Добавление фото субботника

```sql
-- Шаг 1: Вставка изображения
INSERT INTO Image (description, photo)
VALUES (@description, @file);

-- Шаг 2: Связывание субботника с изображением
INSERT INTO CleanDay_Image (cleanday_id, image_id)
VALUES (@id, @new_image_id);
```

- Запросов: **5**
- Задействованные коллекции: `CleanDay`, `Participation`, `Image`, `CleanDay_Image`

---

### Отмена субботника

##### Изменение параметров субботника

```sql
UPDATE CleanDay
SET name = @name,
    begin_date = @begin_date,
    end_date = @end_date,
    organization = @organization,
    area = @area,
    status = @status,
    tags = @tags,
    recommended_count = @recommended_count,
    description = @description,
    location_id = @location_id,
    city_id = @city_id         
WHERE cleanday_id = @id;
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`

---

### Изменение субботника

См. выше:

- [Изменение параметров субботника](#Изменение-параметров-субботника)
- [Добавление фото субботника](#Добавление-фото-субботника)

- Запросов: **2**
- Задействованные коллекции: `CleanDay`

---

### Получение организаторов с самой плохой явкой

```sql
WITH OrganizedCleanDays AS (
    -- Находим все пары пользователь-субботник, где пользователь является организатором
    SELECT DISTINCT
        p.user_id,
        p.cleanday_id
    FROM Participation p
    WHERE p.type = 'Организатор'
),
CleanDayAttendanceStats AS (
    -- Для каждого субботника считаем тех, кто "Точно пойду" и тех из них, кто не пришел
    SELECT
        p.cleanday_id,
        -- Считаем общее количество "Точно пойду"
        COUNT(CASE WHEN p.type = 'Точно пойду' THEN 1 END) AS totalWillGo,
        -- Считаем количество "Точно пойду", но не пришедших (real_presence = false)
        COUNT(CASE WHEN p.type = 'Точно пойду' AND p.real_presence = false THEN 1 END) AS missed
    FROM Participation p
    WHERE EXISTS (SELECT 1 FROM OrganizedCleanDays ocd WHERE ocd.cleanday_id = p.cleanday_id)
      AND p.type = 'Точно пойду'
    GROUP BY p.cleanday_id
),
OrganizerEventRatio AS (
    -- Рассчитываем коэффициент неявки для каждого субботника, организованного пользователем
    SELECT
        ocd.user_id,
        ocd.cleanday_id,
        cas.totalWillGo,
        cas.missed,
        -- Рассчитываем коэффициент, обрабатывая деление на ноль
        CASE
            WHEN cas.totalWillGo > 0 THEN CAST(cas.missed AS REAL) / cas.totalWillGo
            ELSE NULL
        END AS no_show_ratio
    FROM OrganizedCleanDays ocd
    JOIN CleanDayAttendanceStats cas ON ocd.cleanday_id = cas.cleanday_id
    WHERE cas.totalWillGo > 0
),
OrganizerSummary AS (
    -- 4. Считаем средний коэффициент неявки и общее число организованных субботников для каждого организатора
    SELECT
        oer.user_id,
        -- Средний коэффициент неявки по всем субботникам пользователя
        AVG(oer.no_show_ratio) AS avgNoShowRatio,
        -- Общее количество организованных субботников
        (SELECT COUNT(*) FROM OrganizedCleanDays ocd WHERE ocd.user_id = oer.user_id) AS organizedCount
    FROM OrganizerEventRatio oer
    GROUP BY oer.user_id
)
-- Соединяем данные пользователя с вычисленной статистикой
SELECT
    u.*,
    os.organizedCount,
    os.avgNoShowRatio
FROM User u
JOIN OrganizerSummary os ON u.user_id = os.user_id
ORDER BY
    os.avgNoShowRatio DESC; -- Сортируем по убыванию среднего коэффициента неявки
```
- Запросов: **3 на создание промежуточных коллекций и 1 для вывода результата**
- Задействованные коллекции: `User`, `Participation`