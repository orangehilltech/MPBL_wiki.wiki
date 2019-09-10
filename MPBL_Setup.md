## Setup

**ALL API's STARTS WITH /V3/mpbl/**

| Api  | Description |
| --- | --- |
| /migrate GET| Setting teams and players ( users ) to mpbl ( “mpbl field” :status for isolating ) |
| /unset GET| Remove teams and players to mpbl. |

### /unset GET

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
        "message": "Success migrating of teams and players."
    },
    "status": true
}
```