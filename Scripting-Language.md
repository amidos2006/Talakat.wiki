The script is a json file with csv strings in it. In the current version of Talakat, the script consists of two sections:
- **Spawners:** contains all the defined spawners in the game
- **Boss:** contains the sequence of events the boss do based on its health. 

The following code show the structure of the json file:
```
{
    "spawners":{
        ...
    }
    "boss:{
        ...
    }
}
```

The **Spawners** consists of name of spawner and its parameters such as:
```
{
    "spawners":{
        "spiral":{
            "pattern":["bullet"],
            "patternTime":"4",
            "spawnerPhase":"0, 360, 2, 0, circle",
            "spawnedSpeed":"2",
            "spawnedNumber":"2",
            "spawnedAngle":"360"
        },
        "3bullets":{
            "pattern":["bullet"],
            "patternRepeat":"1",
            "spawnedAngle":"30",
            "spawnedNumber":"3",
            "spawnedSpeed": "4"
        }
    }
    "boss":{
        ...
    }
}
```

There is multiple different parameter for the spawners here a list of all of them:
### Spawner Parameters 
*Parameters affecting the current spawner*
- **spawnPattern:**
- **patternTime:**
- **patternRepeat:**
- **spawnerPhase:**
- **spawnerRadius:**

### Spawned Parameters
- **spawnedNumber:**
- **spawnedAngle:**
- **spawnedSpeed:**

### Bullet Parameters
- **bulletRadius:**
- **bulletColor:**