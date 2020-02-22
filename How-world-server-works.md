For understanding of how server works please look into scheme below (**some parts omitted in this scheme**):

![Workflow](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/Workflow1.png "Workflow")

<br/>
<br/>

So, when client send packet to **world server** this packet will be decoded in **world packet manager** and handled by specified **packet handler**. In case, if packet should be broadcasted, handler will put special callback and packets to the `broadcast_callback_queue`.

In parallel with **world server** also **WorldManager** runned. It runs bunch of tasks in the infinite loop. One of that tasks is `process_broadcast`. This task checks if `broadcast_callback_queue` is not empty and if so, get callback and packets for broadcast from it. Next it will pass this data to the `RegionManager` and this callback will be called there with regions data.

#### How callback works

![](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/Workflow2.png)

For broadcasting packets to players `PlayerManager` should be used, for broadcast packets to units `UnitsManager` should be used.

To be continued...