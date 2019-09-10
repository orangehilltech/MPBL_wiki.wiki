## Team Leaderboard

| Api  | Description |
| --- | --- |
| /leaderboard/team?section="pts" GET| Get leading teams per section. **TOP 10** |

| Section  | Description |
| --- | --- |
| pts| Points |
| blk| Block |
| stl| Steal |
| ast| Assist |
| reb| Rebound |

### /leaderboard/team/standing?section="pts" GET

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
            "request": "http://192.168.0.235:3000/v3/mpbl/leaderboard/team/standing?section=%22reb%22",
            "time": 1563435863,
            "count": 10,
            "limit": 10
        },
        "data": [
            {
                "team_id": 262,
                "name": "HTT-ENGUEST",
                "location_preference": "",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/262/c48ba7e724.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/262/thumb_c48ba7e724.png"
                    }
                },
                "score": 57.8
            },
            {
                "team_id": 907,
                "name": "JBBI WOLVES",
                "location_preference": "JBBI WOLVES",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/907/f4863f7d9c.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/907/thumb_f4863f7d9c.png"
                    }
                },
                "score": 56.67
            },
            {
                "team_id": 578,
                "name": "Tepanyaki Badboys",
                "location_preference": "",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "score": 56
            },
            {
                "team_id": 122,
                "name": "CROSSOVR",
                "location_preference": "Any",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/122/2ba9781655.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/122/thumb_2ba9781655.png"
                    }
                },
                "score": 55
            },
            {
                "team_id": 117,
                "name": "STI COLLEGE STA MARIA ",
                "location_preference": "Stamaria",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/117/d5190568e7.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/117/thumb_d5190568e7.png"
                    }
                },
                "score": 54
            },
            {
                "team_id": 589,
                "name": "BLACK MAMBA ENERGY DRINK",
                "location_preference": "West Avenue Quezon City",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/589/0cad1a0870.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/589/thumb_0cad1a0870.png"
                    }
                },
                "score": 53.5
            },
            {
                "team_id": 816,
                "name": "MARIKINA SAPATEROS",
                "location_preference": "MARIKINA",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/816/92ca25e572.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/816/thumb_92ca25e572.png"
                    }
                },
                "score": 53
            },
            {
                "team_id": 864,
                "name": "ROYAL MNL ALL STARS",
                "location_preference": "ROYAL MNL",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/864/9aee20929c.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/864/thumb_9aee20929c.png"
                    }
                },
                "score": 52.25
            },
            {
                "team_id": 577,
                "name": "UAF Pirates",
                "location_preference": "",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "score": 52
            },
            {
                "team_id": 688,
                "name": "HealthGenerals",
                "location_preference": "Project 4 quezon city",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/688/8e0ede5b1f.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/688/thumb_8e0ede5b1f.png"
                    }
                },
                "score": 52
            }
        ]
    }
}