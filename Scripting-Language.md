## Script Architecture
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

## Spawners Section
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
*(Parameters affecting the current spawner)*
- **spawnPattern:** an array of all the objects this spawner will spawn in order. It can be "bullet" (generate a bullet) or "wait" (don't generate anything) or any defined spawner (generate the spawner).
- **patternTime:** an integer number shows how many frames required before the spawner spawns the next object in spawnPattern array (the engine runs in play mode at 60 frames per second).
- **patternRepeat:** an integer number shows how many times to spawn before the spawner dies (0 means forever).
- **spawnerPhase:** a comma separated values (csv) that represent the current spawner phase (in degrees) (default is 0). These csv are used in all the next parameters and they will be explained afterwards.
- **spawnerRadius:** a csv that represent the current spawner radius (does it spawn directly from the center or away from the it?).

### Spawned Parameters
*(Parameters affecting the spawned object)*
- **spawnedNumber:** a csv that represent the number of the spawned object (you can use it to spawn more than one bullet at the same frame). 
- **spawnedAngle:** a csv that represent the angle (in degrees) where the spawned object are spawned over. For example if "spawnedNumber" is 3 and "spawnedAngle" is 360, this means each spawned object have 120 (360/3) degrees between them.
- **spawnedSpeed:** a csv that represent the speed (in pixels/frame) of the spawned object.

### Bullet Parameters
*(Parameters affecting the spawned object if its a bullet)*
- **bulletRadius:** a csv that represent the radius (in pixels) of the generated bullets.
- **bulletColor:** a csv that represent the color (as RGB integer) of the spawned bullet.

The comma separated values (csv) represent how this parameter updates over time. It can be constant value by just using an integer instead of csv. Here is the full list of the values: `minValue, maxValue, rate, time, type`.
- **minValue:** is the minimum value this parameter can have.
- **maxValue:** is the maximum value this parameter can have.
- **rate:** is an integer number added to the current value on every update.
- **time:** is an integer number representing how many frames before this value get updated.
- **type:** is a string representing what will happen when the current value reach "minValue" or "maxValue". The type can be "none", "circle", or "reverse". "none" means nothing will happen it will stick at this value, "circle" means the value will be reseted to minimum or maximum, "reverse" means the rate will be multiplied by -1 to change the direction of change.

## Boss Section
The "boss" section consists of multiple objects that defines the behavior of the boss, for example:
```
{
    "spawners":{
        ...
    },
    "boss":{
        "position": "0.5,0.25"
        "health": "3000"
        "script":[
            {
                "health":"1",
                "events":["spawn, spiral"]
            },
            {
                "health":"0.5",
                "events":["clear, spawners", "spawn, spiral, 1, 270"]
            }
        ]
    }
}
```

The position label contain two numbers where each of them is the position of the boss with respect to the screen, while health contains the number of frames the boss will stay alive. The script section contains sequence of events that fires in order based on the current boss health. For example: `"health":"1"` means if the boss is full health, while `"health":"0.5"` means the boss have 50% health. The events is a comma separated value that force the boss to do something. Here a extensive list of all the events that are supported in the current version of Talakat:
- **spawn event:** spawns the following spawner name. The following two values can be used to shoot the spawner into a certain direction. For example: `spawn, spiral, 1, 270` means spawn a "spiral" spawner and give it speed equal to 1 pixel/frame with a direction equal to 270 degrees.
- **clear event:** clear the following name from the map. The name can be a spawner name, "bullets", or "spawners". If you write a "spawner name", all the spawners with that name will be deleted, "bullets" clears all the bullets on the screen, while "spawners" clear all the spawners on the screen.

