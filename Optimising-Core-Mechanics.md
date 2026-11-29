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

<img width="228" height="45" alt="Screenshot 2026-11-29 140808" src="https://github.com/user-attachments/assets/5292398c-31e9-4c69-b9ab-fd2b6f51e02b" />
<img width="237" height="36" alt="Screenshot 2026-11-29 143127" src="https://github.com/user-attachments/assets/59cd7753-fa4b-4236-b1a8-3a8d6e09e6bf" />\
I began by disabling the original spawning empty game object and the empty game object designated for pooling the clickable objects.\
I then created two new empty game objects, one for a new spawning script and another to contain all the clickable objects on the scene.

<img width="826" height="346" alt="Screenshot 2026-11-29 143314" src="https://github.com/user-attachments/assets/eb289635-05b0-407c-95b4-db10eb5c0598" />\
The ```ClickableSpawner``` script uses a script. Initially, I wanted the script to automatically add all clickables on scene to the list, but this would not work as ```GameObject.FindGameObjectsWithTag("Clickable")``` only looks for active objects in the game scene. All of the clickables would be disabled at the start of the game. Instead, I decided to manually add each clickable to the list by serializing the field, this would let me drag and drop each item into the unity editor, and would let the script access the items without having to look for them or add them to the list each time the game started.

<img width="652" height="486" alt="Screenshot 2026-11-29 143330" src="https://github.com/user-attachments/assets/f33c77fa-2c78-49c6-9237-1f87afdfdb74" />\
The IEnumerator used within the script has not changed much. The coroutine now uses the random range method with the list to enable a random clickable, this makes it look as if a clickable is spawning in a random position on screen. As the clickables, disabled or enabled, are spaced apart evenly, they no longer overlap during gameplay and allow the player to only destroy one clickable at a time.\
The timing between spawns was changed so recording test results would be simpler.

<img width="742" height="257" alt="Screenshot 2026-11-29 143434" src="https://github.com/user-attachments/assets/d5f8735e-361b-421a-98ed-17c9a582bdf7" />\
In the ```TapAreaDestroy``` script the on trigger method can be kept the same as when pooling objects was initially implemented. The script still disables the clickable when it is tapped, allowing it be randomly enabled again by the previous script. This completes the illusion of random spawning and fixes the issue of overlapping clickables.

<img width="177" height="302" alt="Screenshot 2026-11-29 143507" src="https://github.com/user-attachments/assets/f301bd46-0954-44a9-b9ac-dde2d5db29b8" />
<img width="580" height="456" alt="Screenshot 2026-11-29 143523" src="https://github.com/user-attachments/assets/7b1e0830-c60b-42e1-8629-e638c4204d9a" />
<img width="242" height="427" alt="Screenshot 2026-11-29 143601" src="https://github.com/user-attachments/assets/68c1039f-0c5a-415f-acf8-8b969a596c1c" />

Here is the placing of clickables on the scene, the disabling of clickables in the hierarchy, and the dragging and dropping of on scene clickables into the serialized list from the spawning script.

[The result]\
<img width="853" height="480" alt="FixedOverlapping" src="https://github.com/user-attachments/assets/d225910d-feff-4b1d-b804-3670eb7c9127" />\
As this script is now the main spawning script, there is no need for the old one. Instead of deleting the script, I have decided to put it into an unused scripts folder. This is so if any other mechanics require similar code, it can easily be redone. The unused scripts will be deleted at the end of development.\
<img width="220" height="157" alt="Screenshot 2026-11-29 151838" src="https://github.com/user-attachments/assets/4524c4da-ea3e-422a-bf0c-18775b613b72" />

## Fixing Player Tap



