The server's API is mounted at `/api`. This is probably unnecessary but it might prevent route naming conflicts in the future.

A general convention is that when a route includes an ID fragment `<id>`, and a given ID does not match any existing ID for the relevant record type, the route returns a 404.

# `/api/user`

## User information: `/api/user/<id>`

The following routes all take a [ULID](https://github.com/jacobhenn/unistellar/wiki/ULIDs) in the place of `<id>`.

### GET `/api/user/<id>`

Basic profile data of a user with the given user ID.

Example: `GET /api/user/01J8ENR1WRG4P8CY5F7EENWQX2`
```json
{
  "id": "01J8ENR1WRG4P8CY5F7EENWQX2",
  "name": {
    "first": "Amy",
    "last": "Nguyen"
  },
  "username": "choobipanda",
  "university": "01J8ENR1WKN5MFVAJXRDMNDK0R",
  "major": "01J8ENR1WNQ6G20GD896K4KANS",
  "grad_year": 2026
}
```

### GET `/api/user/<id>/following`

List of IDs of users that the user with the given ID is following.

Example: `GET /api/user/01J8ENR1WRG4P8CY5F7EENWQX2/following`
```json
["01J8ENR1WQ3A17MKDG9RAEPA60","01J8ENR1WRDKNFT6ZW29QNK5N5"]
```

### GET `/api/user/<id>/followers`

List of IDs of users that follow the user with the given ID.

Example: `GET /api/user/01J8ENR1WRG4P8CY5F7EENWQX2/followers`
```json
["01J8ENR1WQ3A17MKDG9RAEPA60"]
```

### GET `/api/user/<id>/courses`

List of IDs of courses that the user with the given ID is taking.

Example: `GET /api/user/01J8ENR1WRG4P8CY5F7EENWQX2/courses`
```json
["01J8ENR1WQKWGM9XKHMJPSEM6V","01J8ENR1WQRXB78MMA2PKV50PN","01J8ENR1WP2P1CJWB7J2X6ZTPS","01J8ENR1WQ7KP21JV7WS0RYNDS"]
```

### GET `/api/user/<id>/stats`

Statistics of the given user related to their activity.

Example: `GET /api/user/01J8ENR1WRG4P8CY5F7EENWQX2/stats`
```json
{
  "assignments_completed": 1,
  "secs_worked": 1500
}
```

### GET `/api/user/<id>/activity`

List of activity reported by the given user, sorted in decreasing order of recency.

```json
[
  {
    "time": "2024-09-23T05:30:23.516564427Z",
    "course": {
      "id": "01J8ENR1WQ7KP21JV7WS0RYNDS",
      "code": "CS 2600"
    },
    "assignment": "Quiz 1",
    "data": {
      "kind": "Completed"
    }
  },
  {
    "time": "2024-09-23T05:30:23.516205923Z",
    "course": {
      "id": "01J8ENR1WQ7KP21JV7WS0RYNDS",
      "code": "CS 2600"
    },
    "assignment": "Quiz 1",
    "data": {
      "kind": "WorkedOn",
      "duration_secs": 1500
    }
  }
]
```

### GET `/api/user/<id>/assignment_statuses`

Lists of IDs of assignments planned, in progress, and completed by the user with the given ID.

Example: `GET /api/user/01J8Y4FVJ4TZECP7YWMVK85BDC/assignment_statuses`:
```json
{
  "assignments_planning": [],
  "assignments_in_progress": [],
  "assignments_completed": [
    "01J8Y4FVJ4X6KZ8MDQZ7Y74KJM"
  ]
}
```

## user search: GET `/api/user/search/<search>`

List of IDs and names of users whose usernames or real names match the given search, sorted in increasing order of fuzzy distance with the search string.

Example: `GET /api/user/search/amy`

```json
[
  {
    "id": "01J8ENR1WRG4P8CY5F7EENWQX2",
    "username": "choobipanda",
    "name": {
      "first": "Amy",
      "last": "Nguyen"
    }
  }
]
```

# `/api/uni`

## GET `/api/uni/<id>/students`

List of IDs of users who attend the university with the given ID. *(TODO: maybe this should also return their names in case we want to make a browsing page out of it)*

Example: `GET /api/uni/01J8ENR1WKN5MFVAJXRDMNDK0R/students`
```json
["01J8ENR1WQ3A17MKDG9RAEPA60","01J8ENR1WRG4P8CY5F7EENWQX2"]
```

## GET `/api/uni/search/<search>`

Fuzzy search through universities by name, similar to user search

Example: `GET /api/uni/search/cpp`
```json
[{"id":"01J8ENR1WKN5MFVAJXRDMNDK0R","name":"Cal Poly Pomona"}]
```

# `/api/major`

## GET `/api/major/search/<search>`

Fuzzy search through majors by name

Example: `GET /api/major/search/cs`
```json
[
  {
    "id": "01J8ENR1WNQ6G20GD896K4KANS",
    "name": "Computer Science"
  },
  {
    "id": "01J8ENR1WM62NQ6X2R00FFXH94",
    "name": "Mathematics"
  }
]
```

# `/api/assignment`

## GET `/api/assignment/search/<search>`

Fuzzy search through assignments by name *(TODO: take URL params on this to allow filtering by course etc.)*

Example: `/api/assignment/search/quiz`
```json
[
  {
    "id": "01J8Y4FVJ4X6KZ8MDQZ7Y74KJM",
    "course": "01J8Y4FVJ3QHYJPGPN8KCNYZA8",
    "name": "Quiz 1"
  }
]
```