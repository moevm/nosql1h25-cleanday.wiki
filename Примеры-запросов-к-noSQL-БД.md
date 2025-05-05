
---
### Регистрация нового пользователя
##### Получение пользователя по логину

```
FOR u in User
  FILTER u.login == @login
  RETURN u
```

##### Создание пользователя

```
INSERT {
  first_name: "Иван",
  last_name: "Иванов",
  email: "jane@example.com",
  sex: "male",
  login: "ivan",
  password: "hash",
  about_me: "Обо мне"
} INTO User
RETURN NEW
```

##### Получение городов по имени

```
FOR c IN City
  FILTER LIKE(c.name, CONCAT("%", @name, "%"), true)
  RETURN c
```
```json
{
  "name": "Город"
}
```

##### Добавление города к пользователю

```
INSERT {
  _from: CONCAT("User/", @user_id),
  _to: CONCAT("City/", @city_id)
} INTO lives_in
```
```json
{
  "user_id": 42,
  "city_id": 43
}
```

##### Добавление аватара пользователя

```
LET img = (
  INSERT {
    description: "avatar",
    photo: @file
  }
  RETURN NEW
)

INSERT {
  _from: CONCAT("User/", @user_id),
  _to: img._id
} INTO user_avatar
```
```json
{
  "user_id": 42,
  "file": "file_bytes"
}
```

- Запросов: **5** (Больше если потребуется больше запросов по городам)
- Задействованные коллекции: `User`, `City`, `Photo`

---
### Авторизация пользователя

См выше:
- [Получение пользователя по логину](#Получение-пользователя-по-логину)

- Запросов: **1**
- Задействованные коллекции: `User`

---
### Просмотр информации о своём профиле

##### Получение пользователя по id

```
FOR u in User
  FILTER u.key == @id
  RETURN u
```
```json
{
  "id": 42
}
```

##### Получение города пользователя по его id

```
LET userId = CONCAT("User/", @id)

FOR city IN OUTBOUND userId lives_in
  LIMIT 1
  RETURN city
```
```json
{
  "id": 42
}
```

- Запросов: **2**
- Задействованные коллекции: `User`, `City`

---
### Обновление данных пользователя

См выше:
- [Получение городов по имени](#Получение-городов-по-имени)
- [Добавление города к пользователю](#Добавление-города-к-пользователю)
##### Изменение данных пользователя по его id

```
UPDATE @id WITH @changes IN User
```
```json
{
  "id": 42,
  "changes": {
    "first_name": "Иван",
    "last_name": "Иванов",
    "email": "jane@example.com",
    "sex": "male",
    "login": "ivan",
    "password": "hash",
    "about_me": "Обо мне"
  }
}
```

##### Удаление связи города с пользователем по id

```
LET userId = CONCAT("User/", @user_id)

FOR edge IN lives_in
  FILTER edge._from == userId
  REMOVE edge IN lives_in
```
```json
{
  "user_id": 42
}
```

##### Обновление аватара пользователя

```
LET userId = CONCAT("User/", @user_id)

FOR file IN 1..1 OUTBOUND userId user_avatar
  UPDATE file WITH {
    photo: @file
  } IN File
  RETURN NEW
```
```json
{
  "user_id": 42,
  "file": "file_bytes"
}
```

- Запросов: **1-3** (1 для стандартных аттрибутов, 2 для города, 1 для аватара)
- Задействованные коллекции: `User`, `City`
---
### Просмотр всех пользователей

См. выше:
- [Получение города пользователя по его id](#Получение-города-пользователя-по-его-id)

##### Получение пользователей с пагинацией

```
FOR u in User
  LIMIT @offset, @count
  RETURN u
```
```json
{
  "offset": 0,
  "count": 10
}
```

**Прим.** Здесь и далее запрос на получение города объединяется с запросом на получение пользователей.

- Запросов: **1**
- Задействованные коллекции: `User`, `City`

---
### Поиск пользователей по совпадению

##### Получение пользователей с фильтрацией по атрибутам

```
LET filterObject = @filter_params

FOR u IN User
  FILTER 
    (LENGTH(FOR key IN ATTRIBUTES(filterObject) FILTER LIKE(u[key], CONCAT("%", filterObject[key], "%"), true) RETURN 1) == LENGTH(ATTRIBUTES(filterObject)))
  LIMIT @offset, @limit
  RETURN u
```
```json
{
  "filter_params": {
    "key": "value"
  },
  "offset": 0,
  "limit": 10
}
```

- Запросов: **1**
- Задействованные коллекции: `User`, `City`

---
### Сложный поиск пользователей по атрибутам

См. выше:
- [Получение пользователей с фильтрацией по атрибутам](#Получение-пользователей-с-фильтрацией-по-атрибутам)

- Запросов: **1**
- Задействованные коллекции: `User`, `City`

---
### Фильтрация пользователей по атрибуту

##### Получение пользователей с сортировкой

```
FOR u in User
  SORT u.first_name ASC
  LIMIT @offset, @count
  RETURN u
```
```json
{
  "offset": 0,
  "count": 10
}
```

**Прим.**  Другие условия сортировки строятся похожим образом.

- Запросов: **1**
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

```
LET userId = CONCAT("User/", @id)

FOR p IN OUTBOUND userId has_participation
  FOR cl_day IN OUTBOUND p participation_in
    RETURN cl_day
```

- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`, `CleanDay`

---
### Просмотр списка субботников, которые организовал пользователь

##### Получение организованных пользователем субботников

```
LET userId = CONCAT("User/", @id)

FOR p IN OUTBOUND userId has_participation
  FILTER p.type == "organiser"
  FOR cl_day IN OUTBOUND p participation_in
    RETURN cl_day
```

- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`, `CleanDay`

---
### Просмотр всех субботников

##### Получение субботников с пагинацией

```
FOR cd in CleanDay
  LIMIT @offset, @count
  RETURN cd
```
```json
{
  "offset": 0,
  "count": 10
}
```

##### Получение города, в котором проходит субботник, по его id

```
LET cdId = CONCAT("CleanDay/", @id)

FOR city IN OUTBOUND cdId takes_place_in
  LIMIT 1
  RETURN city
```
```json
{
  "id": 42
}
```

**Прим.** Здесь и далее запрос на получение города объединяется с запросом на получение субботника.

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`

---
### Поиск субботников по совпадению

##### Получение субботников с фильтрацией по атрибутам

```
LET filterObject = @filter_params

FOR cd IN CleanDay
  FILTER 
    (LENGTH(FOR key IN ATTRIBUTES(filterObject) FILTER LIKE(cd[key], CONCAT("%", filterObject[key], "%"), true) RETURN 1) == LENGTH(ATTRIBUTES(filterObject)))
  LIMIT @offset, @limit
  RETURN u
```
```json
{
  "filter_params": {
    "key": "value"
  },
  "offset": 0,
  "limit": 10
}
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `City`

---
### Сложный поиск субботников по атрибутам

См. выше:
- [Получение субботников с фильтрацией по атрибутам](#Получение-субботников-с-фильтрацией-по-атрибутам)

**Прим.** В данном случае условия фильтрации будут динамичными.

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

```
FOR cd in CleanDay
  FILTER cd.key == @id
  RETURN cd
```
```json
{
  "id": 42
}
```

##### Получение локации субботника по его id

```
LET cdId = CONCAT("CleanDay/", @id)

FOR loc IN OUTBOUND cdId at_location
  LIMIT 1
  RETURN loc
```
```json
{
  "id": 42
}
```

##### Получение фото субботника по его id

```
LET cdId = CONCAT("CleanDay/", @id)

FOR file IN 1..1 OUTBOUND cdId cleanday_image
  RETURN file
```
```json
{
  "id": 42
}
```


- Запросов: **3**
- Задействованные коллекции: `CleanDay`, `City`, `Location`

---
### Просмотр списка всех участников субботника
##### Получение всех участников субботника

```
LET cdId = CONCAT("CleanDay/", @id)

FOR par IN INBOUND cdId participation_in
  FOR user IN INBOUND par has_participation
    LIMIT 1
    RETURN user
```
```json
{
  "id": 42
}
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Просмотр списка участников субботника, подходящих под определенное условие
##### Получение всех участников субботника с условием

```
LET cdId = CONCAT("CleanDay/", @id)

FOR par IN INBOUND cdId participation_in
  FOR user IN INBOUND par has_participation
    LIMIT 1
    FILTER user.first_name == "Олег"
    RETURN user
```
```json
{
  "id": 42
}
```

##### Получение участников, не пришедших на субботник

```
FOR u IN User
  FOR p IN OUTBOUND u has_participation
    FILTER p.type == "Точно пойду"
      AND p.real_presence == false
    RETURN DISTINCT u
```

**Прим.** Условие фильтрации в реальных запросах может варьироваться

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Просмотр списка участников субботника с определенным статусом участия
##### Получение всех участников субботника с определённым статусом участия

```
LET cdId = CONCAT("CleanDay/", @id)

FOR par IN INBOUND cdId participation_in
  FILTER par.type == @state
  FOR user IN INBOUND par has_participation
    LIMIT 1
    RETURN user
```
```json
{
  "id": 42,
  "state": "will_go"
}
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Просмотр истории активности участников субботника

##### Получение логов активности субботника

```
LET cdId = CONCAT("CleanDay/", @id)

FOR logEntry IN INBOUND cdId relates_to_cleanday

  LET user = FIRST(FOR user IN OUTBOUND logEntry relates_to_user
    LIMIT 1
    RETURN user)
  LET comment = FIRST(FOR comment IN OUTBOUND logEntry relates_to_comment
    LIMIT 1
    RETURN comment)
    
  RETURN {
    entry: logEntry,
    user: user,
    comment: comment
  }
```
```json
{
  "id": 42
}
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Log`, `User`, `Comment`

---
### Участие в субботнике

##### Добавление участия пользователя с типом

```
LET userId = CONCAT("User/", @user_id)
LET cleanDayId = CONCAT("CleanDay/", @cleanday_id)

LET par = FIRST(
  INSERT {
  type: @participation_type,
  stat: 0
  } INTO Participation
  RETURN NEW
)

INSERT {
  _from: userId,
  _to: par._id
} INTO has_participation

INSERT {
  _from: par._id,
  _to: cleanDayId
} INTO participation_in
```
```json
{
  "user_id": 42,
  "cleanday_id": 43,
  "participation_type": "will_go"
}
```

- Запросов: **3**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Изменить участие в субботнике
##### Обновление участия пользователя

```
LET userId = CONCAT("User/", @user_id)
LET cleanDayId = CONCAT("CleanDay/", @cleanday_id)

FOR par IN OUTBOUND userId has_participation
  FOR cd IN OUTBOUND par participation_in
    FILTER cd._id == cleanDayId
    
    UPDATE par WITH {
      type: @participation_type
    } IN Participation
```
```json
{
  "user_id": 42,
  "cleanday_id": 43,
  "participation_type": "will_go"
}
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Добавление комментария

##### Добавления комментария пользователя в субботнике

```
LET userId = CONCAT("User/", @user_id)
LET cleanDayId = CONCAT("CleanDay/", @cleanday_id)

FOR par IN OUTBOUND userId has_participation
  FOR cd IN OUTBOUND par participation_in
    FILTER cd._id == cleanDayId
    
    LET comm = FIRST(
      INSERT {
        text: @text,
        time: @time
      } INTO Comment
      RETURN NEW
    )
    
    INSERT {
      _from: par._id,
      _to: comm._id
    } INTO authored
    
    INSERT {
      _from: cd._id,
      _to: comm._id
    } INTO has_comment
```

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`, `Comment`

---
### Просмотр всех организованных пользователем субботников

См. выше:
- [Получение организованных пользователем субботников](#Получение-организованных-пользователем-субботников)

- Запросов: **1**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`

---
### Организация нового субботника

Cм. выше:
- [Получение городов по имени](#Получение-городов-по-имени)
##### Создание нового субботника

```
LET locationId = CONCAT("Location/", @location_id)
LET cityId = CONCAT("City/", @city_id)
LET userId = CONCAT("User/", @user_id)

LET cleanDay = FIRST(
  INSERT {
    name: @name,
    begin_date: @begin_date,
    end_date: @end_date,
    organization: @organization,
    area: @area,
    status: @status,
    tags: @tags,
    recommended_count: @recommended_count,
    description: @description
  } INTO CleanDay
  RETURN NEW
)

INSERT {
  _from: cleanDay._id,
  _to: locationId
} INTO at_location

INSERT {
  _from: cleanDay._id,
  _to: cityId
} INTO takes_place_in

LET participation = FIRST(
  INSERT {
    type: "organiser",
    stat: 0
  } INTO Participation
  RETURN NEW
)

INSERT {
  _from: userId,
  _to: participation._id
} INTO has_participation

INSERT {
  _from: participation._id,
  _to: cleanDay._id
} INTO participation_in

RETURN {
  cleanDay,
  participation
}
```
```json
{
  "location_id": 42,
  "city_id": 43,
  "user_id": 44,
  "name": "name",
  "begin_date": "timestamp",
  "end_date": "timestamp",
  "organization": null,
  "area": 200,
  "status": "planned",
  "tags": [
    "tag1"
  ],
  "recommended_count": 20,
  "description": "super duper"
}
```

##### Добавление фото субботника

```
LET cdId = CONCAT("CleanDay/", @id)

LET img = FIRST(
  INSERT {
    description: @description,
    photo: @file
  } INTO File
  RETURN NEW
)

INSERT {
  _from: cdId,
  _to: img._id
} INTO cleanday_image

RETURN img
```
```json
{
  "id": 42,
  "file": "file_buffer",
  "description": "file_buffer"
}
```

- Запросов: **7**
- Задействованные коллекции: `CleanDay`, `Participation`, `User`, `City`, `Location`, `Photo`

---

### Отмена субботника

##### Изменение параметров субботника

```
UPDATE @id WITH @changes IN CleanDay
```
```json
{
  "id": 42,
  "changes": {
    "status": "canceled"
  }
}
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

##### Получение организаторов с самой плохой явкой

```
FOR u IN User
  LET organizedCDs = (
    FOR p IN OUTBOUND u has_participation
      FILTER p.type == "Организатор"
      FOR cd IN OUTBOUND p participation_in
        RETURN DISTINCT cd
  )
  FILTER LENGTH(organizedCDs) > 0

  LET stats = (
    FOR cd IN organizedCDs
      LET totalWillGo = LENGTH(
        FOR pr IN INBOUND cd._id participation_in
          FILTER pr.type == "Точно пойду"
          RETURN 1
      )
      LET missed = LENGTH(
        FOR pr IN INBOUND cd._id participation_in
          FILTER pr.type == "Точно пойду"
            AND pr.real_presence == false
          RETURN 1
      )
      FILTER totalWillGo > 0
      RETURN {
        cleandayId: cd._id,
        totalWillGo,
        missed,
        ratio: missed / totalWillGo
      }
  )

  LET avgNoShowRatio = AVERAGE(stats[*].ratio)

  SORT avgNoShowRatio DESC

  RETURN {
    organizer: u,
    organizedCount: LENGTH(organizedCDs),
    stats,
    avgNoShowRatio
  }
```
- Запросов: **1**
- Задействованные коллекции: `User`, `Participation`, `CleanDay`