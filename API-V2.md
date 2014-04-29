## Basic Authentication


```
curl -v -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST 
http://localhost:3000/api/v2/users/sign_in -d "{\"user_login\":{\"email\":\"email\",\"password\":\"pwd\"}}"
```


## Match Entry
```
curl -X POST -H "Content-Type: application/json" -d '{
"class": "Druid", 
"oppclass": "Warlock",
"result": "Victory",
"coin":"false", 
"mode":"Ranked", 
"oppname":"Reynad", 
"slot":2, 
"notes":"Owned Him"}' 
localhost:3000/api/v2/matches/new?auth_token=secret
```
To create other match types, simply use `"mode":"Arena"` or `"mode":"Casual"`.

### Parameters

* **userkey** - required
* **mode** - Accepts `Arena`, `Casual`, and `Ranked` 
* **class** - The player's class (e.g. "Mage", "Hunter", etc.)
* **oppclass** - The opponent's class (e.g. "Mage", "Hunter", etc.)
* **result** - The result of the match - accepts `Victory`, `Defeat`, `Draw`
* **coin** - Whether or not the user had the coin - accepts `true`, `false`
* **numturns** - The number of turns the user had in the match
* **duration** - The duration of the match in seconds
* **notes** - Any notes to add to the match
* **slot** - The deck slot number from 1 to 9 - required when `mode` is `Casual` or `Ranked`
* **ranklvl** - If mode is `Ranked` this will set the exact rank level - accepts `1` to `25`


## New Arena Run
```
curl -X POST -H "Content-Type: application/json" -d '{ "class": "Druid" }' 
localhost:3000/api/v2/arena_runs/new?auth_token=secret
```

## Show User's Decks
```
http://localhost:3000/api/v2/decks/show?auth_token=1ksXxGzZLY2jx9SaTWDT
```