Base URL https://young-earth-96781.herokuapp.com/sdelab/get

### REST endpoints:

**GET /peopleList**

returns the list of all people with a minimal content 

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idPerson": 1,
    "firstname": "Andrea",
    "lastname": "galloni",
    "birthday": 725670000000
  },
  {
    "idPerson": 2,
    "firstname": "Edoardo",
    "lastname": "galloni",
    "birthday": 520732800000
  },
  {
    "idPerson": 3,
    "firstname": "Guido",
    "lastname": "galloni",
    "birthday": -488332800000
  },
  {
    "idPerson": 4,
    "firstname": "Giacomo",
    "lastname": "Mene",
    "birthday": 771379200000
  }
]
```


**GET /person/{idPerson}**

Returns the complete person profile

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
{
  "idPerson": 1,
  "firstname": "Andrea",
  "lastname": "galloni",
  "birthday": 725670000000,
  "dailyGoals": [
    {
      "idGoal": 4,
      "idPerson": 1,
      "value": null,
      "question": "Did You eat Mandarinas ?"
    },
    {
      "idGoal": 5,
      "idPerson": 1,
      "value": null,
      "question": "Did You eat Bananas ?"
    },
    {
      "idGoal": 7,
      "idPerson": 1,
      "value": null,
      "question": "Did You run?"
    }
  ],
  "goals": [
    {
      "idGoal": 1,
      "idMeasureDefinition": 2,
      "idPerson": 1,
      "operator": "lt",
      "value": "77",
      "reachDate": "F"
    },
    {
      "idGoal": 2,
      "idMeasureDefinition": 4,
      "idPerson": 1,
      "operator": "lt",
      "value": "60",
      "reachDate": "F"
    }
  ],
  "currentHealth": [
    {
      "measureType": "height",
      "measureValue": "140",
      "measureValueType": "integer",
      "dateRegistered": 866073600000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      }
    },
    {
      "measureType": "weight",
      "measureValue": "89",
      "measureValueType": "double",
      "dateRegistered": 1454886000000,
      "measureDefinition": {
        "idMeasureDefinition": 2,
        "measureType": "weight",
        "measureValueType": "double"
      }
    }
  ],
  "measure": [
    {
      "idMeasureHistory": 1,
      "measureValue": "55",
      "dateRegistered": 802915200000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      }
    },
    {
      "idMeasureHistory": 2,
      "measureValue": "110",
      "dateRegistered": 834537600000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      }
    }
  ]
}
```


**GET /person/{idPerson}/goals**

Returns all goals of a person with related measure definitions

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idGoal": 1,
    "idMeasureDefinition": 2,
    "idPerson": 1,
    "operator": "lt",
    "value": "77",
    "reachDate": "F",
    "measureDefinition": {
      "idMeasureDefinition": 2,
      "measureType": "weight",
      "measureValueType": "double"
    }
  },
  {
    "idGoal": 2,
    "idMeasureDefinition": 4,
    "idPerson": 1,
    "operator": "lt",
    "value": "60",
    "reachDate": "F",
    "measureDefinition": {
      "idMeasureDefinition": 4,
      "measureType": "hrate",
      "measureValueType": "integer"
    }
  },
  {
    "idGoal": 3,
    "idMeasureDefinition": 5,
    "idPerson": 1,
    "operator": "lt",
    "value": "120",
    "reachDate": "F",
    "measureDefinition": {
      "idMeasureDefinition": 5,
      "measureType": "pressureMax",
      "measureValueType": "integer"
    }
  }
]
```


**GET /person/{idPerson}/dailygoals**

Returns all DailyGoals of a person.

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idGoal": 4,
    "idPerson": 1,
    "value": "F",
    "question": "Did You eat Mandarinas ?"
  },
  {
    "idGoal": 5,
    "idPerson": 1,
    "value": "F",
    "question": "Did You eat Bananas ?"
  },
  {
    "idGoal": 7,
    "idPerson": 1,
    "value": "F",
    "question": "Did You do run?"
  }
]
```

**DELETE /person/{idPerson}/dailygoals/{dgId}**

Deletes the DailyGoal with the given id

+ **Success:** 204



**POST /person/{idPerson}/dailygoals**

Takes a list of daily goals and returns the score obtained.

+ **Success:** 200
+ **Error:** 500/400

Request body:

```json
[
  {
    "idGoal": 1,
    "idPerson": 1,
    "value": "T",
    "question": "Did You Walk at least 30 min?"
  },
  {
    "idGoal": 2,
    "idPerson": 1,
    "value": "T",
    "question": "Did You eat vegetables today?"
  },
  {
    "idGoal": 3,
    "idPerson": 1,
    "value": "F",
    "question": "Did You all daily exercises?"
  }
]
````

Response body:

```json
{
  "total": "300",
  "reached": "200"
}
```

**POST /person/{idPerson}/dailygoals/saveorupdate**

+ **Success:** 200
+ **Error:** 500/400

Request body:

```json
  {
    "idPerson": 1,
    "value": "F",
    "question": "Did You take all medicines?"
  }
````

Response body:

```json
{
  "idGoal": 11,
  "idPerson": 1,
  "value": "F",
  "question": "Did You take all medicines?"
}
```

**POST /person/{idPerson}/measure/{measureName}**

Stores the new measure on the database and checks if the 
goal is reached, in positive case it will return a Song
in case the goal is not met a quotation is returned.

+ **Success:** 200
+ **Error:** 500/400

Request body:

```json
  {
    "measureValue": "55"
  }
````

Response body:

```json
  {
    "reached": "T",
    "author": "Luminol",
    "content": "https://soundcloud.com/steven-wilson/luminol"
  }
```


**POST /internal/people/{idPerson}/goals**

+ **Success:** 200
+ **Error:** 500/400

Request body:

```json

````

Response body:

```json


```