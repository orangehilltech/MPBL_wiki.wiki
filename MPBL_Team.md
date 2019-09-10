## Teams

| Api  | Description |
| --- | --- |
| /teams GET| Get all teams. **with limit and search (ex: localhost:3000/v3/mpbl/teams?limit=23&search="")**. |
| /teams/:id GET| Get data of specific team. |
| /teams/members/:id GET| Get members of specific team. |

### /teams/members/:id GET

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
            "request": "http://192.168.0.235:3000/v3/mpbl/teams/members/928",
            "time": 1563434997,
            "count": 19,
            "limit": null
        },
        "data": [
            {
                "id": 11137,
                "user_id": 11889,
                "first_name": "CARL",
                "last_name": "SORIANO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 2,
                "official_role": 0,
                "jersey_number": 0
            },
            {
                "id": 11138,
                "user_id": 11890,
                "first_name": "ERWILSON",
                "last_name": "SANTOS",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 1,
                "official_role": 0,
                "jersey_number": 7
            },
            {
                "id": 11139,
                "user_id": 11891,
                "first_name": "PAOLO",
                "last_name": "JAVELONA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 3,
                "official_role": 0,
                "jersey_number": 11
            },
            {
                "id": 11140,
                "user_id": 11892,
                "first_name": "ARBEN",
                "last_name": "DIONSON",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 4,
                "official_role": 0,
                "jersey_number": 13
            },
            {
                "id": 11141,
                "user_id": 11893,
                "first_name": "LIYOD",
                "last_name": "CASTOR",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 5,
                "official_role": 0,
                "jersey_number": 15
            },
            {
                "id": 11142,
                "user_id": 11894,
                "first_name": "JOPHER",
                "last_name": "CUSTODIO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 17
            },
            {
                "id": 11143,
                "user_id": 11895,
                "first_name": "JOHN PAUL",
                "last_name": "CAUILAN",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 18
            },
            {
                "id": 11144,
                "user_id": 11896,
                "first_name": "HAADI",
                "last_name": "PORTO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 22
            },
            {
                "id": 11145,
                "user_id": 11897,
                "first_name": "MARK",
                "last_name": "TALLO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 26
            },
            {
                "id": 11146,
                "user_id": 11898,
                "first_name": "LOUIE",
                "last_name": "MEDALLA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 28
            },
            {
                "id": 11147,
                "user_id": 11899,
                "first_name": "JUSTIN",
                "last_name": "ALANO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 30
            },
            {
                "id": 11148,
                "user_id": 11900,
                "first_name": "JAN JULIUS",
                "last_name": "COLINA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 45
            },
            {
                "id": 11149,
                "user_id": 11901,
                "first_name": "ARTURO",
                "last_name": "DIMAS",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 91
            },
            {
                "id": 11150,
                "user_id": 11902,
                "first_name": "JERICK",
                "last_name": "CAСADA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 100
            },
            {
                "id": 11151,
                "user_id": 11903,
                "first_name": "ARNOLD",
                "last_name": "DANGANA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 101
            },
            {
                "id": 11152,
                "user_id": 11904,
                "first_name": "JEFF",
                "last_name": "JAVILLONAR",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 102
            },
            {
                "id": 11153,
                "user_id": 11905,
                "first_name": "JEROME",
                "last_name": "ORTEGA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 103
            },
            {
                "id": 11154,
                "user_id": 11906,
                "first_name": "SPENCER",
                "last_name": "PRETTA",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 104
            },
            {
                "id": 11155,
                "user_id": 11907,
                "first_name": "WILLIAM",
                "last_name": "VASALIO",
                "game_position": "Shooting Guard",
                "image": {
                    "url": null,
                    "thumb": {
                        "url": null
                    }
                },
                "role": 0,
                "official_role": 0,
                "jersey_number": 105
            }
        ]
    }
}
```

### /teams/:id GET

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
            "request": "http://192.168.0.235:3000/v3/mpbl/teams/928",
            "time": 1563434875,
            "count": 1,
            "limit": 1
        },
        "data": {
            "id": 928,
            "name": "BACOLOD MATERS SARDINES",
            "image": {
                "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/928/304feb33e8.png",
                "thumb": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/928/thumb_304feb33e8.png"
                }
            },
            "location_preference": "BACOLOD",
            "team_leader": 450,
            "win": 0,
            "lose": 0,
            "team_manager": true,
            "member": [
                {
                    "team_id": 928,
                    "user_id": 11889,
                    "first_name": "CARL",
                    "last_name": "SORIANO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 0
                },
                {
                    "team_id": 928,
                    "user_id": 11890,
                    "first_name": "ERWILSON",
                    "last_name": "SANTOS",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 7
                },
                {
                    "team_id": 928,
                    "user_id": 11891,
                    "first_name": "PAOLO",
                    "last_name": "JAVELONA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 11
                },
                {
                    "team_id": 928,
                    "user_id": 11892,
                    "first_name": "ARBEN",
                    "last_name": "DIONSON",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 13
                },
                {
                    "team_id": 928,
                    "user_id": 11893,
                    "first_name": "LIYOD",
                    "last_name": "CASTOR",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 15
                },
                {
                    "team_id": 928,
                    "user_id": 11894,
                    "first_name": "JOPHER",
                    "last_name": "CUSTODIO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 17
                },
                {
                    "team_id": 928,
                    "user_id": 11895,
                    "first_name": "JOHN PAUL",
                    "last_name": "CAUILAN",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 18
                },
                {
                    "team_id": 928,
                    "user_id": 11896,
                    "first_name": "HAADI",
                    "last_name": "PORTO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 22
                },
                {
                    "team_id": 928,
                    "user_id": 11897,
                    "first_name": "MARK",
                    "last_name": "TALLO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 26
                },
                {
                    "team_id": 928,
                    "user_id": 11898,
                    "first_name": "LOUIE",
                    "last_name": "MEDALLA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 28
                },
                {
                    "team_id": 928,
                    "user_id": 11899,
                    "first_name": "JUSTIN",
                    "last_name": "ALANO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 30
                },
                {
                    "team_id": 928,
                    "user_id": 11900,
                    "first_name": "JAN JULIUS",
                    "last_name": "COLINA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 45
                },
                {
                    "team_id": 928,
                    "user_id": 11901,
                    "first_name": "ARTURO",
                    "last_name": "DIMAS",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 91
                },
                {
                    "team_id": 928,
                    "user_id": 11902,
                    "first_name": "JERICK",
                    "last_name": "CAСADA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 100
                },
                {
                    "team_id": 928,
                    "user_id": 11903,
                    "first_name": "ARNOLD",
                    "last_name": "DANGANA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 101
                },
                {
                    "team_id": 928,
                    "user_id": 11904,
                    "first_name": "JEFF",
                    "last_name": "JAVILLONAR",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 102
                },
                {
                    "team_id": 928,
                    "user_id": 11905,
                    "first_name": "JEROME",
                    "last_name": "ORTEGA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 103
                },
                {
                    "team_id": 928,
                    "user_id": 11906,
                    "first_name": "SPENCER",
                    "last_name": "PRETTA",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 104
                },
                {
                    "team_id": 928,
                    "user_id": 11907,
                    "first_name": "WILLIAM",
                    "last_name": "VASALIO",
                    "game_position": "Shooting Guard",
                    "image": {
                        "url": null,
                        "thumb": {
                            "url": null
                        }
                    },
                    "jersey_number": 105
                }
            ]
        }
    }
}
```

### /teams GET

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
            "request": "http://localhost:3000/v3/mpbl/teams?search=%22%22",
            "time": 1563779361,
            "count": 2,
            "limit": 10
        },
        "data": [
            {
                "id": 928,
                "name": "BACOLOD MATERS SARDINES",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/928/304feb33e8.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/928/thumb_304feb33e8.png"
                    }
                },
                "location_preference": "BACOLOD",
                "team_leader": 450,
                "win": 0,
                "lose": 0,
                "team_manager": true
            },
            {
                "id": 930,
                "name": "BACOOR STRIKERS",
                "image": {
                    "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/930/8308ffeffd.png",
                    "thumb": {
                        "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/930/thumb_8308ffeffd.png"
                    }
                },
                "location_preference": "BACOOR",
                "team_leader": 451,
                "win": 0,
                "lose": 0,
                "team_manager": true
            }
        ]
    }
}
```