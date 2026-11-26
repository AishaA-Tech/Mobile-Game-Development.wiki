# Optimising Core Mechanics

## Pooling Objects

I wanted to attempt adding a pooling objects mechanic to my game. According to J.Vernughanan.(2025), pooling objects lowers the frequency of garbage collection, shortens pauses in frame pacing, and creates a smoother performance. Pooling reduces the possibility of crashes on lower end devices, lowers memory bandwidth (resulting in longer battery life), and creates predictable life cycles for objects.

I wanted to pool the intended monster objects within my game, which for now are the spawning circle prefabs.\
<img width="280" height="42" alt="Screenshot 2026-11-08 230106" src="https://github.com/user-attachments/assets/3d798e38-92e5-4f9e-af73-4385114b9a19" />
<img width="142" height="165" alt="Screenshot 2026-11-08 230117" src="https://github.com/user-attachments/assets/58733ef5-738b-47b1-9832-8d6c6ff158e7" />\
I started off by creating an empty game object and a designated pooling script for the clickables (spawning monsters).

To create the pooling script I used a reference stated in the  file ```MobileClickerGameREADME.md```

<img width="840" height="707" alt="Screenshot 2026-11-08 235202" src="https://github.com/user-attachments/assets/a288d506-7fb3-468c-b6e7-cec1900e5e59" />\
Here is the pooling script for the clickables.

<img width="747" height="367" alt="Screenshot 2026-11-08 235219" src="https://github.com/user-attachments/assets/f4ef02d5-7acc-49ea-ad4f-0bdec1c31b9b" />\
<img width="658" height="422" alt="Screenshot 2026-11-08 235227" src="https://github.com/user-attachments/assets/0a561d14-74ab-4ce2-a7db-a6ea11af7b62" />\
The pooling script required other scripts to be edited. As clickables are pooled, their spawning and destruction mechanics would have to altered. This is the spawn clickables script edits.

The destruction mechanic was changed to a disabling mechanic (only for the clickable).\
<img width="665" height="212" alt="Screenshot 2026-11-08 235239" src="https://github.com/user-attachments/assets/68991708-661d-47c3-8980-2373a1336774" />

The result:\
<img width="853" height="480" alt="PoolingObjectsAttempt" src="https://github.com/user-attachments/assets/4bfcb743-1ab2-413d-b3c0-b130f4548b55" />\
In the hierarchy, the clickable objects are not destroyed. They are enabled and disabled, if there is no disabled clickable to enable, a new clickable object will be created and added to the pool.

## Fixing overlapping objects

In the game, objects can currently spawn on top of each other. This can decrease the game performance significantly because unity will focus computational resources on unnecessary collision checks. As the objects are of the same type, putting them on different layers and editing the layer collision matrix would be very inefficient.
An alternative option would be taking away the pooling from clickable objects, and instead utilising unity's enabling and disabling functions. Clickable objects can be put on scene and set to inactive/disabled, put into a list, and randomly be enabled. This would give the illusion of random spawning while fixing the overlapping issue.
Furthermore, the pooling mechanic can instead be applied to the tap destroy prefab. This will further be elaborated on later.
