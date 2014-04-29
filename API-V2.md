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

## New Arena Run
```
curl -X POST -H "Content-Type: application/json" -d '{ "class": "Druid" }' 
localhost:3000/api/v2/arena_runs/new?auth_token=secret
```

## Show User's Decks
```
http://localhost:3000/api/v2/decks/show?auth_token=1ksXxGzZLY2jx9SaTWDT
```