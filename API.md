All of the API endpoints return standard JSON objects or arrays of JSON objects.

## Advantages API

`GET /api/advantages`

Returns an alphabetized array of all Advantages, with all fields included.

`GET /api/advantages/:id`

Returns the single Advantage with ID :id, with all fields included.

## Challenges API

`GET /api/challenges`

Returns an alphabetized array of all Challenges, with all fields included.

`GET /api/challenges/:id`

Returns the single Challenge with ID :id, with all fields included.

## Characters API

`GET /api/characters`

Returns an alphabetized array of Characters where the Character's status is "Active" (2), with only the character name, player name, and public blurb included.

`GET /api/characters/:id`

Returns the single Character with ID :id, regardless of status, with only the character name, player name, and public blurb included.

## True Selves API

`GET /api/true_selves`

Returns an alphabetized array of True Selves with all fields included.

`GET /api/true_selves/:id`

Returns the single True Self with ID :id, with all fields included.