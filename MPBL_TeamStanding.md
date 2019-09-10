## Team Leaderboard

| Api  | Description |
| --- | --- |
| /standing GET| Get current standing of teams. |

### /standing GET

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
      "request": "http://localhost:3000/v3/mpbl/standing",
      "time": 1565832698,
      "count": 31,
      "limit": 10
    },
    "data": [
      {
        "team_id": 955,
        "name": "PASAY VOYAGERS",
        "location_preference": "PASAY",
        "image": {
          "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/955/1e6edf6b35.png",
          "thumb": {
            "url": "https://storage.googleapis.com/crossovr-bucket/images/team/logo/955/thumb_1e6edf6b35.png"
          }
        },
        "gp": 1,
        "win": 2,
        "lose": 0,
        "win_percent": 100,
        "streak": 2
      }
    ]
  }
}

