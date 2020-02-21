This is how world manager works.

![](https://github.com/sergio-ivanuzzo/idewave-core/blob/master/Wiki/Images/WorldMgrDiagram.png)

World manager runs tasks at each iteration in loop with delay equals to `min_timeout` option from **Config.yml**.
(Current value is 0.01)

Current tasks are: **broadcasting packets** and **change weather**. Weather task has own delay timer.