This is **world packet** which can be used for spawning new or changing existing objects.

In general, it has next structure:

![](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Docs/Images/UpdatePct1.png)


where each batch in turn has next structure:

![](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Docs/Images/UpdatePct2.png)

`update_type` here may take next values:
* VALUES = 0
* MOVEMENT = 1
* CREATE_OBJECT = 2 (for entities without position: item, bag etc)
* CREATE_OBJECT2 = 3 (for entities with position in space: gameobjects, corpses, creatures, players etc)
* OUT_OF_RANGE_OBJECTS = 4
* NEAR_OBJECTS = 5

`guid` contains of mask and guid. When you send unpacked guid you also send `0xff` mask (already implemented). Otherwise, packed guid already includes needed mask.