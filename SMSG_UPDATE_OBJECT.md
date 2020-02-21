This is **world packet** which can be used for spawning new or changing existing objects.
<br/>
<br/>
<br/>

In general, it has next structure:
<br/>
<br/>

![SMSG_UPDATE_OBJECT structure](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/UpdatePct1.png "SMSG_UPDATE_OBJECT structure")

<br/>
<br/>
where each batch in turn has next structure:
<br/>
<br/>
<br/>

![batch structure](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/UpdatePct2.png "batch structure")
<br/>
<br/>
<br/>

`update_type` here may take next values:
```
VALUES                   = 0
MOVEMENT                 = 1
CREATE_OBJECT            = 2    # for entities without position: item, bag etc
CREATE_OBJECT2           = 3    # for entities with position in space: gameobjects, corpses, creatures, players etc
OUT_OF_RANGE_OBJECTS     = 4
NEAR_OBJECTS             = 5
```

`guid` contains of mask and guid. When you send unpacked guid you also send `0xff` mask (already implemented). Otherwise, packed guid already includes needed mask.

`object_type` may take next values:
```
OBJECT          = 0  # 0x01 (object)
ITEM            = 1  # 0x03 (object, item)
CONTAINER       = 2  # 0x07 (object, item, container)
UNIT            = 3  # 0x09 (object, unit)
PLAYER          = 4  # 0x19 (object, unit, player)
GAME_OBJECT     = 5  # 0x21 (object, game_object)
DYNAMIC_OBJECT  = 6  # 0x41 (object, dynamic_object)
CORPSE          = 7  # 0x81 (object, corpse)
```
<br/>
<br/>
Movement data contains of next parts:
<br/>
<br/>

![Movement data structure](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/UpdatePct3.png "Movement data structure")
