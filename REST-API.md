## GET /employee/all/brief
**Request:**

empty

**Response:**
```json
[
    {
        "id":1,
        "firstName":"Иван",
        "lastName":"Иванов",
        "middleName":"Иванович",
        "hrName":"Бежецкова Е.",
        "employmentTimestamp":"2017-07-10 16:30:00",
        "workflow":[
            {
                "step":1,
                "name":"Сотрудник добавлен в систему",
                "status":"COMPLETE"
            },
            {
                "step":3,
                "name":"Ставятся задачи на испытательный срок",
                "status":"IN_PROCESS"
            },
            {
                "step":10,
                "name":"Успешное прохождение испытательного срока",
                "status":"INCOMPLETE"
            }
        ]
    }
]
```
## GET /employee/all
**Request:**

empty

**Response:**
```json
[
    {
        "id":1,
        "fullName":"Иванов Иван Иванович",
        "email":"ivanov@hh.ru",
        "insideLink":"inside.hh.ru/ivanov",
        "position":"Разработчик",
        "chiefName":"Крылов Виталий Анатольевич",
        "chiefEmail":"v.krylov@hh.ru",
        "chiefInsideLink":"inside.hh.ru/krylov",
        "mentorName":"Гусев Виктор Петрович",
        "mentorEmail":"v.gusev@hh.ru",
        "mentorInsideLink":"inside.hh.ru/gusev",
        "hrName":"Бежецкова Екатерина",
        "hrEmail":"e.bezetskova@hh.ru",
        "hrInsideLink":"inside.hh.ru/bezetskova",
        "employmentTimestamp":"2017-07-10 00:00:00",
        "probationEndTimestamp":"2017-10-10 00:00:00",
        "workflow":[
            {
                "step":1,
                "name":"Сотрудник добавлен в систему",
                "status":"COMPLETE",
                "deadlineTimestamp":"2017-07-10 17:00:00"
            },
            {
                "step":3,
                "name":"Ставятся задачи на испытательный срок",
                "status":"IN_PROCESS",
                "deadlineTimestamp":"2017-07-16 15:00:00"
            },
            {
                "step":10,
                "name":"Успешное прохождение испытательного срока",
                "status":"INCOMPLETE",
                "deadlineTimestamp":"2017-10-10 00:00:00"
            }
        ]
    }
]
```

## GET /employee/{id}
**Request:**

{id} - идентификатор сотрудника

**Response:**
```json
{
    "id":1,
    "fullName":"Иванов Иван Иванович",
    "email":"ivanov@hh.ru",
    "insideLink":"inside.hh.ru/ivanov",
    "position":"Разработчик",
    "chiefName":"Крылов Виталий Анатольевич",
    "chiefEmail":"v.krylov@hh.ru",
    "chiefInsideLink":"inside.hh.ru/krylov",
    "mentorName":"Гусев Виктор Петрович",
    "mentorEmail":"v.gusev@hh.ru",
    "mentorInsideLink":"inside.hh.ru/gusev",
    "hrName":"Бежецкова Екатерина",
    "hrEmail":"e.bezetskova@hh.ru",
    "hrInsideLink":"inside.hh.ru/bezetskova",
    "employmentTimestamp":"2017-07-10 00:00:00",
    "probationEndTimestamp":"2017-10-10 00:00:00",
    "workflow":[
        {
            "step":1,
            "name":"Сотрудник добавлен в систему",
            "status":"COMPLETE",
            "deadlineTimestamp":"2017-07-10 17:00:00"
        },
        {
            "step":3,
            "name":"Ставятся задачи на испытательный срок",
            "status":"IN_PROCESS",
            "deadlineTimestamp":"2017-07-16 15:00:00"
        },
        {
            "step":10,
            "name":"Успешное прохождение испытательного срока",
            "status":"INCOMPLETE",
            "deadlineTimestamp":"2017-10-10 00:00:00"
        }
    ],
    "comments":[
        {
            "postTimestamp":"2017-07-11 16:54:42",
            "text":"Попинать начальника чтобы не забыл поставить задачи",
            "step":3
        }
    ]
}
```
