## Matches

| Api  | Description |
| --- | --- |
| /matches GET| Get all matches. **with limit (ex: localhost:3000/v3/mpbl/teams?limit=23)**. |

| status | equivalent|
| --- | --- |
| 0 | Not yet started |
| 1 | On-going |
| 2 | Finished |
| 3 | Overdue/Cancelled |
| 4 | Win by default |

### /matches GET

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
            "request": "http://192.168.0.235:3000/v3/mpbl/matches?limit=23",
            "time": 1563435166,
            "count": 1,
            "limit": 23
        },
        "data": [
            {
                "id": 911,
                "status": 1,
                "date": "2019-06-12",
                "time": "6:00 PM - 8:00 PM",
                "resched": false,
                "winner_id": 0,
                "score_team_a": 0,
                "score_team_b": 0,
                "scorer_a_id": 53,
                "scorer_b_id": 54,
                "tournament_id": 69,
                "team_a": {
                    "id": 934,
                    "name": "BICOL VOLCANOES",
                    "image": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/934/a866e4da90.png",
                        "thumb": {
                            "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/934/thumb_a866e4da90.png"
                        }
                    },
                    "location_preference": "BICOL",
                    "members": 19,
                    "team_leader": 455,
                    "win": 0,
                    "lose": 0
                },
                "team_b": {
                    "id": 931,
                    "name": "BASILAN STEEL",
                    "image": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/931/6d051dca4e.png",
                        "thumb": {
                            "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/931/thumb_6d051dca4e.png"
                        }
                    },
                    "location_preference": "BASILAN",
                    "members": 22,
                    "team_leader": 452,
                    "win": 0,
                    "lose": 0
                }
            }
        ]
    }
}
```