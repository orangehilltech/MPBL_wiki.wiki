## Setup

**ALL API's STARTS WITH /V3/mpbl/**

| Api  | Description |
| --- | --- |
| /boxscore/{:match_id} GET| Get list of players with stats. |
| /comparison/{:match_id} GET| Get team a and team b score comparison. |
| /play_by_play/{:match_id} GET| Get play by play of specific match. |

### /play_by_play/{:match_id} GET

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
            "request": "http://localhost:3000/v3/mpbl/play_by_play/327",
            "time": 1564130801,
            "count": 1,
            "limit": 1
        },
        "data": [
            {
                "id": 2,
                "event": "sample",
                "types": "sample",
                "actions": "sample",
                "match_id": 327,
                "local_id": "327210-2",
                "scorer_id": 210,
                "team_id": 369,
                "time_marker": 720000,
                "time": "12:00"
            }
        ]
    }
}
```

### /comparison/{:match_id} GET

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
            "request": "http://localhost:3000/v3/mpbl/comparison/730",
            "time": 1564126986,
            "count": 1,
            "limit": 1
        },
        "data": {
            "id": 730,
            "winner_id": 867,
            "score_team_a": 77,
            "score_team_b": 67,
            "scheduled_match_id": 925,
            "date": "2019-05-12",
            "time": "1:50 PM - 3:05 PM",
            "tournament_image": {
                "url": "https://storage.googleapis.com/crossovr-bucket/images/tournament/logo/58/b8ef2f6622.png",
                "thumb": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/tournament/logo/58/thumb_b8ef2f6622.png"
                }
            },
            "tournament_id": 58,
            "quarter": "1st",
            "team_a": {
                "id": 867,
                "name": "SWEET SOLUTIONS",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/867/65b43a58b8.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/867/thumb_65b43a58b8.png"
                    }
                },
                "location_preference": "SWEET SOLUTIONS",
                "time_out": 2,
                "members": 21,
                "team_leader": 391,
                "win": 2,
                "lose": 3,
                "first_quarter": 39,
                "second_quarter": 0,
                "third_quarter": 14,
                "fourth_quarter": 24,
                "field_goals": "27/60 [45%]",
                "team_foul": 0,
                "pot": 0,
                "three_points": "8/19 [42%]",
                "two_points": "19/41 [46%]",
                "free_throws": "15/27 [55%]",
                "assists": 14,
                "o_rebound": 17,
                "d_rebound": 28,
                "steals": 5,
                "blocks": 2,
                "turnovers": 6
            },
            "team_b": {
                "id": 872,
                "name": "MIT BAZINGA",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/872/023acc3ba0.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/872/thumb_023acc3ba0.png"
                    }
                },
                "location_preference": "MIT BAZINGA",
                "time_out": 2,
                "members": 23,
                "team_leader": 396,
                "win": 0,
                "lose": 5,
                "first_quarter": 67,
                "second_quarter": 0,
                "third_quarter": 0,
                "fourth_quarter": 0,
                "field_goals": "19/63 [30%]",
                "team_foul": 0,
                "pot": 0,
                "three_points": "8/31 [25%]",
                "two_points": "11/32 [34%]",
                "free_throws": "21/28 [75%]",
                "assists": 14,
                "o_rebound": 12,
                "d_rebound": 22,
                "steals": 8,
                "blocks": 5,
                "turnovers": 13
            }
        }
    }
}
```

### /boxscore/{:match_id} GET

#### Send
```

```
#### Receive
```
{
    "response": {
        "message": "Success removing teams and players to mpbl.
."
    },
    "status": true
}
```

### /migrate GET

#### Send
```
{
	"team_id": [928, 930]
}
```
#### Receive
```
{
    "response": {
        "message": {
            "id": 730,
            "score_team_a": 77,
            "score_team_b": 67,
            "scheduled_match_id": 925,
            "tournament_image": {
                "url": "https://storage.googleapis.com/crossovr-bucket/images/tournament/logo/58/b8ef2f6622.png",
                "thumb": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/tournament/logo/58/thumb_b8ef2f6622.png"
                }
            },
            "tournament_id": 58,
            "team_a": {
                "id": 867,
                "name": "SWEET SOLUTIONS",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/867/65b43a58b8.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/867/thumb_65b43a58b8.png"
                    }
                },
                "members": 21,
                "players": [
                    {
                        "user": {
                            "id": 10516,
                            "first_name": "LINUS",
                            "last_name": "REYES",
                            "contact_number": null,
                            "email": null,
                            "role": "player"
                        },
                        "pts": 5,
                        "min": 0,
                        "fgm": 1,
                        "fga": 1,
                        "three_pm": 0,
                        "three_pa": 0,
                        "two_pm": 1,
                        "two_pa": 1,
                        "stl": 0,
                        "ftm": 3,
                        "fta": 6,
                        "oreb": 3,
                        "dreb": 4,
                        "reb": 7,
                        "ast": 3,
                        "tov": 0,
                        "blk": 0,
                        "pf": 0,
                        "fp": 0,
                        "dd2": 0,
                        "td3": 0,
                        "ftms": 3,
                        "three_ms": 0,
                        "two_ms": 0,
                        "jersey_number": 101,
                        "image": {
                            "url": null,
                            "thumb": {
                                "url": null
                            }
                        },
                        "game_position": "PF"
                    }
                ]
            },
            "team_b": {
                "id": 872,
                "name": "MIT BAZINGA",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/872/023acc3ba0.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/872/thumb_023acc3ba0.png"
                    }
                },
                "members": 23,
                "players": [
                    {
                        "user": {
                            "id": 10615,
                            "first_name": "NIKKO",
                            "last_name": "ECHANO",
                            "contact_number": null,
                            "email": null,
                            "role": "player"
                        },
                        "pts": 0,
                        "min": 0,
                        "fgm": 0,
                        "fga": 1,
                        "three_pm": 0,
                        "three_pa": 0,
                        "two_pm": 0,
                        "two_pa": 1,
                        "stl": 0,
                        "ftm": 0,
                        "fta": 0,
                        "oreb": 0,
                        "dreb": 0,
                        "reb": 0,
                        "ast": 0,
                        "tov": 0,
                        "blk": 0,
                        "pf": 0,
                        "fp": 0,
                        "dd2": 0,
                        "td3": 0,
                        "ftms": 0,
                        "three_ms": 0,
                        "two_ms": 1,
                        "jersey_number": 101,
                        "image": {
                            "url": null,
                            "thumb": {
                                "url": null
                            }
                        },
                        "game_position": "PF"
                    }
                ]
            }
        }
    },
    "status": true
}
```