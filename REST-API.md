## GET /employee/all
**Request:**

empty

**Response:**
```json
[
  {
    "id": 1,
    "firstName": "Джон",
    "lastName": "МакКлейн",
    "middleName": "МакКлейн",
    "hrName": "Гейтс Билл",
    "employmentTimestamp": "2018-03-31 08:53:46",
    "workflow": [
      {
        "id": 8,
        "type": "ADD",
        "status": "CURRENT"
      },
      {
        "id": 7,
        "type": "TASK_LIST",
        "status": "NOT_DONE"
      },
      {
        "id": 6,
        "type": "WELCOME_MEETING",
        "status": "NOT_DONE"
      },
      {
        "id": 5,
        "type": "INTERIM_MEETING",
        "status": "NOT_DONE"
      },
      {
        "id": 4,
        "type": "INTERIM_MEETING_RESULT",
        "status": "NOT_DONE"
      },
      {
        "id": 3,
        "type": "FINAL_MEETING",
        "status": "NOT_DONE"
      },
      {
        "id": 2,
        "type": "FINAL_MEETING_RESULT",
        "status": "NOT_DONE"
      },
      {
        "id": 1,
        "type": "QUESTIONNAIRE",
        "status": "NOT_DONE"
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
  "id": 1,
  "self": {
    "id": 3,
    "firstName": "Джон",
    "lastName": "МакКлейн",
    "middleName": "МакКлейн",
    "email": "die@hard.com",
    "inside": "john"
  },
  "chief": {
    "id": 1,
    "firstName": "Гусев",
    "lastName": "Леонид",
    "middleName": "Викторович",
    "email": "l.gusev@hh.ru",
    "inside": "gusev"
  },
  "mentor": {
    "id": 1,
    "firstName": "Гусев",
    "lastName": "Леонид",
    "middleName": "Викторович",
    "email": "l.gusev@hh.ru",
    "inside": "gusev"
  },
  "hr": {
    "id": 1,
    "firstName": "Билл",
    "lastName": "Гейтс",
    "middleName": null,
    "email": "gates@microsoft.com",
    "inside": "gates"
  },
  "employmentTimestamp": "2018-03-31 08:53:46",
  "workflow": [
    {
      "id": 8,
      "type": "ADD",
      "status": "CURRENT",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 7,
      "type": "TASK_LIST",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 6,
      "type": "WELCOME_MEETING",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 5,
      "type": "INTERIM_MEETING",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 4,
      "type": "INTERIM_MEETING_RESULT",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 3,
      "type": "FINAL_MEETING",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 2,
      "type": "FINAL_MEETING_RESULT",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    },
    {
      "id": 1,
      "type": "QUESTIONNAIRE",
      "status": "NOT_DONE",
      "deadlineTimestamp": null,
      "comment": null
    }
  ]
}
```
