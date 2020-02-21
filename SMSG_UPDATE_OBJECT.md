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
<br/>
<br/>
Update flags:
```
UPDATEFLAG_NONE                     = 0x0000
UPDATEFLAG_SELF                     = 0x0001
UPDATEFLAG_TRANSPORT                = 0x0002
UPDATEFLAG_HAS_ATTACKING_TARGET     = 0x0004
UPDATEFLAG_LOWGUID                  = 0x0008
UPDATEFLAG_HIGHGUID                 = 0x0010
UPDATEFLAG_LIVING                   = 0x0020
UPDATEFLAG_HAS_POSITION             = 0x0040
```
<br/>
<br/>

Movement flags contains of next values:
```
NONE               = 0x00000000
FORWARD            = 0x00000001
BACKWARD           = 0x00000002
STRAFE_LEFT        = 0x00000004
STRAFE_RIGHT       = 0x00000008
TURN_LEFT          = 0x00000010
TURN_RIGHT         = 0x00000020
PITCH_UP           = 0x00000040
PITCH_DOWN         = 0x00000080
WALK_MODE          = 0x00000100        # Walking
ONTRANSPORT        = 0x00000200        # Used for flying on some creatures
LEVITATING         = 0x00000400
ROOT               = 0x00000800
FALLING            = 0x00001000
FALLINGFAR         = 0x00004000
SWIMMING           = 0x00200000        # appears with fly flag also
ASCENDING          = 0x00400000        # swim up also
CAN_FLY            = 0x00800000
FLYING             = 0x01000000
FLYING2            = 0x02000000        # Actual flying mode
SPLINE_ELEVATION   = 0x04000000        # used for flight paths
SPLINE_ENABLED     = 0x08000000        # used for flight paths
WATERWALKING       = 0x10000000        # prevent unit from falling through water
SAFE_FALL          = 0x20000000        # active rogue safe fall spell (passive)
HOVER              = 0x40000000
```

<br/>
<br/>

Builder data contains of `number of mask blocks`, `mask blocks` and `update data`. `UpdateBlocksBuilder` builds this part depend on update object fields list.