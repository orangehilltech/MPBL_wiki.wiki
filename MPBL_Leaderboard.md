## Leaderboard

| Api  | Description |
| --- | --- |
| /leaderboard?section="pts" GET| Get leading players per section. **TOP 10** |

| Section  | Description |
| --- | --- |
| pts| Points |
| blk| Block |
| stl| Steal |
| ast| Assist |
| reb| Rebound |

### /leaderboard?section="pts" GET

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
            "request": "http://192.168.0.235:3000/v3/mpbl/leaderboard?section=%22pts%22&tournament_id=56",
            "time": 1563435986,
            "count": 10,
            "limit": 10
        },
        "data": [
            {
                "user_id": 10871,
                "first_name": "PLAYER 102",
                "last_name": "PHENOM_102",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 121,
                "score": 18
            },
            {
                "user_id": 10855,
                "first_name": "GAB",
                "last_name": "DAGANGON",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 105,
                "score": 15
            },
            {
                "user_id": 10852,
                "first_name": "HESED",
                "last_name": "GABO",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 102,
                "score": 13
            },
            {
                "user_id": 11553,
                "first_name": "ALEXANDER",
                "last_name": "NUYLES",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 102,
                "score": 11.5
            },
            {
                "user_id": 10851,
                "first_name": "JEFF ",
                "last_name": "VIERNES",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "PF",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 101,
                "score": 11
            },
            {
                "user_id": 11552,
                "first_name": "RONJAY",
                "last_name": "BUENAFE",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 0,
                "score": 10.75
            },
            {
                "user_id": 11703,
                "first_name": "PAUL",
                "last_name": "SANGA",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 11,
                "score": 10
            },
            {
                "user_id": 11734,
                "first_name": "MARK",
                "last_name": "AYONAYON",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/user/player/profile/11734/475457d2c5.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/user/player/profile/11734/thumb_475457d2c5.png"
                    }
                },
                "game_position": "PF",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 18,
                "score": 10
            },
            {
                "user_id": 10854,
                "first_name": "JHAPS",
                "last_name": "BAUTISTA",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 104,
                "score": 8
            },
            {
                "user_id": 11754,
                "first_name": "SAN JUAN",
                "last_name": "KNIGHTS",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "game_position": "Shooting Guard",
                "level": 1,
                "level_title": "Novice",
                "jersey_number": 106,
                "score": 8
            }
        ]
    }
}
```