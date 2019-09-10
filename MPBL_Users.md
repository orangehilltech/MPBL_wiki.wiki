## Users

| Api  | Description |
| --- | --- |
| /users/signup POST| Create new account for MPBL. |
| /users/authenticate POST| Log in using the account created. **Must be verified** |
| /users/authenticate/firebase POST| Log in through firebase. (Facebook, Google) |
| /users/:id GET| Get specific player. |
| /users/stats/:id GET| Get specific stats of player. |
| /users GET| Get all players. **with limit and search (ex: localhost:3000/v3/mpbl/users?limit=23&search="")**|

### /users GET

#### Send
```

```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users?limit=1&search=%22%22",
            "time": 1563434447,
            "count": 1,
            "limit": 1
        },
        "data": [
            {
                "user_id": 11889,
                "username": "carsor100011890",
                "first_name": "CARL",
                "last_name": "SORIANO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 0
            }
        ]
    }
}
```

### /users/stats/:id GET

#### Send
```

```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users/stats/2",
            "time": 1563434323,
            "count": 1,
            "limit": 1
        },
        "data": {
            "gp": 3,
            "min": 20,
            "pts": 12,
            "fgm": 4.67,
            "fga": 4.67,
            "fg_percent": 33.33,
            "three_pm": 2.67,
            "three_pa": 2.67,
            "three_percent": 33.33,
            "ftm": 0,
            "fta": 0,
            "ft_percent": 0,
            "oreb": 1.67,
            "dreb": 2,
            "reb": 3.67,
            "ast": 4.33,
            "tov": 0.67,
            "blk": 3.67,
            "pf": 1.67,
            "fp": 0,
            "dd2": 0,
            "td3": 0,
            "plus_minus": 0,
            "stl": 3.33,
            "ftms": 0,
            "three_ms": 0,
            "two_ms": 0,
            "two_pm": 2,
            "two_pa": 2
        }
    }
}
```

### /users/:id GET

#### Send
```
```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users/2",
            "time": 1563434224,
            "count": 1,
            "limit": 1
        },
        "data": {
            "id": 2,
            "username": "junelalto",
            "email": "junelalto@gmail.com",
            "first_name": "Junel",
            "last_name": "Alto",
            "contact_number": "9065849860",
            "role": "player",
            "official_user_id": null,
            "player": {
                "user_id": 2,
                "birthday": "07/27/2013",
                "gender": "male",
                "weight": 0,
                "height": 0,
                "basketball_experience": "1",
                "game_position": "Shooting Guard",
                "games_played": 0,
                "challenge_played": 0,
                "ppg": 24,
                "apg": 8,
                "rpg": 12,
                "fg": 58,
                "jersey_number": 3,
                "level": 1,
                "level_title": "Novice",
                "has_team": true,
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/user/player/profile/2/03c02c8a76.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/user/player/profile/2/thumb_03c02c8a76.png"
                    }
                },
                "teams": [
                    {
                        "team_id": 33
                    },
                    {
                        "team_id": 91
                    },
                    {
                        "team_id": 120
                    },
                    {
                        "team_id": 127
                    },
                    {
                        "team_id": 788
                    },
                    {
                        "team_id": 790
                    }
                ]
            },
            "coach": null,
            "referee": null,
            "court": null
        }
    }
}
```

### /users/authenticate/firebase POST

#### Send
```
{
    "token": "EAAdZCHUlnxN4BALvhtTOhEau9CqQzgaA15Et7NBAKAvXuVQBPIl29klN9CNMjx21jjdQqR2XZAwjtJusJEOiCok2LIy7FeI7JUAK5LedmpGztZCo3hDN3ZBNxhr9ZBMLT5mMLiMl0BAsRvwAjipufV94uuv6QZC6UZCVGG9a1hyEb8OZAZAcZCDrZBeFy5Tb9IMToYFv1UZBo63xJZBuL9OwHAyRn"
}
```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users/authenticate",
            "time": 1563434077,
            "count": 1,
            "limit": 1
        },
        "data": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxNCwidXNlcm5hbWUiOiJhcmRyaWFubiIsImVtYWlsIjoic29tZXRoaW5nbmhlcmVAZ21haWwuY29tIiwiZmlyc3RfbmFtZSI6ImFyZHJpYW4iLCJsYXN0X25hbWUiOiJlbnJpcXVleiIsIm1vYmlsZV9udW1iZXIiOm51bGwsImV4cCI6MTU2NDAzODg3N30.JmTgCHuFLPHSIdF8xa8cFNzqZenw-8v-0tZL6kW4jio"
    }
}
```

### /users/authenticate POST

#### Send
```
{
	"username": "somethingnhere@gmail.com",
	"password": "0123456"
}
```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users/authenticate",
            "time": 1563434077,
            "count": 1,
            "limit": 1
        },
        "data": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxNCwidXNlcm5hbWUiOiJhcmRyaWFubiIsImVtYWlsIjoic29tZXRoaW5nbmhlcmVAZ21haWwuY29tIiwiZmlyc3RfbmFtZSI6ImFyZHJpYW4iLCJsYXN0X25hbWUiOiJlbnJpcXVleiIsIm1vYmlsZV9udW1iZXIiOm51bGwsImV4cCI6MTU2NDAzODg3N30.JmTgCHuFLPHSIdF8xa8cFNzqZenw-8v-0tZL6kW4jio"
    }
}
```

### /users/signup POST

#### Send
```
{
    "username": "ardriann",
    "first_name": "ardrian",
    "last_name": "enriquez",
    "email": "somethingnhere@gmail.com",
    "password": "0123456",
    "confirm_password":"0123456"
}
```
#### Receive
```
{
    "response": {
        "meta": {
            "version": 1,
            "code": 200,
            "status": "true",
            "request": "http://192.168.0.235:3000/v3/mpbl/users/signup",
            "time": 1563433977,
            "count": 1,
            "limit": 1
        },
        "data": "Please check your email to verify your account."
    }
}
```