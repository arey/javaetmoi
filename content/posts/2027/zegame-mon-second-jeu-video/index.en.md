---
title: "ZeGame: my second video game, from DirectX 6 to WebAssembly"
description: "A look back at ZeGame, my isometric role-playing game written in C++ and assembly between 1998 and 2001: engine, algorithms, tools and WebAssembly port."
date: "2027-01-02T06:00:00+01:00"
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2027/01/zegame-my-second-video-game/
author: Antoine Rey
categories:
  - experience-report
tags:
  - c++
  - assembleur
  - algorithme
  - pattern
  - open-source
  - genai
usePageBundles: true
featureImage: ecran-chargement-logo-nains.jpg
featureImageAlt: "ZeGame loading screen: the gateway to a dwarf city and the game's logo, a grimacing dwarf in a red cap"
featureImageCap: "The game's loading screen and logo, drawn by Jojotonic."
thumbnail: ecran-chargement-logo-nains.jpg
toc: true
summary: |-
  In 2019, I published a post about [Black Hell, my first video game](/en/2019/02/black-hell-my-first-video-game/), written in 1996 in **Turbo Pascal** and
  **x86 assembly** when I was in high school.

  Today, more than 25 years after its last release, I would like to introduce you to my **second video game**, **ZeGame**, written in **C++** and
  **assembly** between 1998 and 2001, while I was a student.
  With more than **50,000 lines of code**, it is without a doubt my most ambitious personal project.
  Back then, it is worth remembering, there was no AI coding assistant to generate the code, and no IDE with brilliant completion and refactoring.

  I have just given it a second life under the name **ZeGame Reborn**, a port you can play
  [right in your browser](https://arey.github.io/zegame-reborn/). I tell the story of this revival at the end of the post.
  Until then, "Reborn" will refer to this 2026 version.

  ![Isometric view of ZeGame Reborn: the hero stands near a railway track, among dead leaves and ruins](/2027/01/zegame-mon-second-jeu-video/premiere-carte-zegame-reborn.jpg)
---

In 2019, I published a post about [Black Hell, my first video game](/en/2019/02/black-hell-my-first-video-game/), written in 1996 in **Turbo Pascal** and
**x86 assembly** when I was in high school.

Today, more than 25 years after its last release, I would like to introduce you to my **second video game**, **ZeGame**, written in **C++** and
**assembly** between 1998 and 2001, while I was a student.
With more than **50,000 lines of code**, it is without a doubt my most ambitious personal project.
Back then, it is worth remembering, there was no AI coding assistant to generate the code, and no IDE with brilliant completion and refactoring.

I have just given it a second life under the name **ZeGame Reborn**, a port you can play
[right in your browser](https://arey.github.io/zegame-reborn/). I tell the story of this revival at the end of the post.
Until then, "Reborn" will refer to this 2026 version.

## Once upon a time, ZeGame

### The team

In June 1998, after we had met on discussion forums ([Usenet](https://en.wikipedia.org/wiki/Usenet)) and developer mailing lists (eGroups),
I started ZeGame as a duo with **Joël Mouclier** (_Jojotonic_):
I coded the isometric 3D engine and the editors on my own, while he imagined the world and created the graphics.
Already a published comic book author ([_Dragons_](https://www.bedetheque.com/serie-1989-BD-Dragons-Contremarche-Mouclier.html) and
[_Sémio_](https://www.bedetheque.com/serie-2541-BD-Semio.html)), Jojotonic was a talented freelance computer artist, which would get him hired
by [Infogrames](https://en.wikipedia.org/wiki/Infogrames) the following year.

In May 1999, [**Guy-Roger Duvert**](https://en.wikipedia.org/wiki/Guy-Roger_Duvert) (an amateur composer at the time, now a film composer and the director of
the feature film [Virtual Revolution](https://www.allocine.fr/film/fichefilm_gen_cfilm=247756.html)) came across the game's web page and
offered his compositions for free: he completed our trio as musician, then as scriptwriter.
Even after Joël gradually stepped back in the summer of 1999, it was this team of three that carried ZeGame through to 2001.

### The theme

No more shoot 'em ups. Time for a single-player **role-playing game** (RPG) inspired by the games we had played in the 90s:
_Zelda_, _Ultima_ (7 and Underworld), _Baldur's Gate_, _Fallout_, _The Elder Scrolls_ and even Final Fantasy 7.
ZeGame plunges the player into a deliberately quirky universe: **the world of the Dwarfs**.
Far from classic medieval fantasy (no dragons, no traditional magic), you play a young human who makes his way, choice after choice, through a setting that is
both enchanting and industrial, Jules Verne style (the French touch). Steam engines, pipes and rusty metal line the 3 levels on offer.

Forced back to the surface by a lack of underground resources, **erudite dwarfs** build factories and subways there, while their giant mushrooms,
infected by a bacterium, turn hostile.
With its **peaceful humans**, **harebrained ogres** in overalls armed with adjustable wrenches, copper **robots** piloted from the inside, and alchemist monks
wielding gas grenades and flamethrowers to outsmart everyone, the ZeGame adventure was clearly tongue-in-cheek and full of parody.

![Isometric view of ZeGame Reborn: the hero stands near a railway track, among dead leaves and ruins](premiere-carte-zegame-reborn.jpg)
_The hero at the start of the first map, in ZeGame Reborn._

### Open source

The first public version of the game, 1.00 alpha for Windows, dates back to December 30, 1999.
On October 14, 2000, I released its source code and a development kit, followed in November by the source code of the tools.
The source code was also freely available on **SourceForge** through [**CVS**](https://en.wikipedia.org/wiki/Concurrent_Versions_System).
Remember, back then there was no Git, no SVN, and certainly no GitHub.

To archive the project (for posterity?), in 2020 I put the source code on GitHub, [github.com/arey/zegame](https://github.com/arey/zegame),
along with its original website: [arey.github.io/zegame](https://arey.github.io/zegame/) (a mirror of [zegame.free.fr](http://zegame.free.fr/)).

A little anecdote: at the very beginning of the game, a first website had been put online by Jojotonic.
Then, in early 2000, it was hosted by **BabelOueb**, a free French-language web portal and host dedicated exclusively to video games.
ZeGame had its own **domain name**, www\.zegame.net, which can still be seen on the
[Internet Archive's Wayback Machine](https://web.archive.org/web/20000902035955/http://www.zegame.net/).

### Recognition

![Antoine Rey in front of his booth at the Milia 2000 trade show, next to a PC running ZeGame:right](stand-milia-2000.jpg "My booth at Milia 2000, with the words “winner - Joystick Competition”. On the screen, ZeGame is running on a 700 MHz Athlon provided by AMD.")

In February 2000, the project gained unexpected visibility:
I won the contest organized by the now-defunct [**Joystick magazine**](https://en.wikipedia.org/wiki/Joystick_(magazine)) to exhibit ZeGame at the
[**Milia 2000**](https://www.lesechos.fr/2000/02/les-valeurs-des-jeux-video-a-la-fete-pour-louverture-du-salon-francais-du-multimedia-737811) multimedia
trade show in Cannes, from February 15 to 18.
During the show, I ran a booth in the AMD area of the Game Developer Village and attended talks on developer/publisher relations.
There I ran into [Ian Livingstone](https://en.wikipedia.org/wiki/Ian_Livingstone), one of the authors of _Fighting Fantasy_.
Right behind my booth was that of [Chris Roberts](https://en.wikipedia.org/wiki/Chris_Roberts_(video_game_developer)), the creator of
[_Wing Commander_](https://en.wikipedia.org/wiki/Wing_Commander_(video_game)), and his brother Erin, who had both worked on the series before
founding [Digital Anvil](https://en.wikipedia.org/wiki/Digital_Anvil). It made me smile:
that game was one of the first PC titles I played, at my friend Patrick's house.
Another nod to my past: in the aisles, you could play **_Empire of the Ants_**, the Microids strategy game adapted from Bernard Werber's novel.
I had worked on it [as a programmer](https://mobygames.com/game/2784/les-fourmis/credits) during an internship in the summer of 1999.

My win in the Milia contest is mentioned in issue 113 of _Joystick_, March 2000, page 16:

| [![Cover of Joystick magazine issue 113, March 2000::largeur_300](joystick-113-couverture.jpg)](joystick-113-couverture.jpg) | [![Page 16 of Joystick magazine issue 113: the Concours Milia article announces ZeGame's win::largeur_300](joystick-113-page-16.jpg)](joystick-113-page-16.jpg) |
| :---: | :---: |
| The cover | Page 16, in French (click to enlarge) |

_Source: [Joystick issue 113, March 2000, page 16](https://dn790007.ca.archive.org/0/items/joystick113/Joystick%20113_text.pdf) (Internet Archive)_

Right after Milia, on February 22, I was invited, along with my cousin, onto the set of **JVTV**, the video game show of the web TV channel
[**CanalWeb**](https://fr.wikipedia.org/wiki/CanalWeb) (link in French), hosted by Sébastien Lubrano.
This appearance introduced the game to a wider audience and led to a hosting offer from BabelOueb, which is how
_www\.zegame.net_ came to be.

## The foundations

### A homemade game engine

In the late 90s, there was no [Unity](https://unity.com/) and no [Godot](https://godotengine.org/):
developing a video game meant developing its engine first. ZeGame's engine had to be able to:

![A dwarf in red presents a large book of plans, between a bookcase, a workbench and a kiosk:right::largeur_300](architecte-nain.png "A dwarf architect with his plans. Artwork by Jojotonic.")

- **Display** the world in isometric 3D, at up to 33 frames per second, with its shadows and transparency.
- **Animate** characters and objects: the hero runs, jumps and strikes, vases shatter.
- **Provide the sound**: play the background music and manage the sound effects, which get quieter as you move away from them.
- **Obey** the player, on the keyboard as well as the gamepad.
- **Move** the non-player characters (NPCs) around obstacles.
- **Script** encounters: strike a vase, and a renegade dwarf might well come out of it.
- **Load** the maps, images and sounds.
- **Offer a multiplayer mode** over the Internet, the height of modernity in 2001.

Each of these features can be matched with a more or less homemade module. Fortunately, ZeGame did not reinvent everything.
Hardware management relied mostly on [**Microsoft DirectX**](https://en.wikipedia.org/wiki/DirectX), already massively used by
video game developers at the time.

| Module         | ZeGame (2001)                              | Reborn (2026) |
| -------------- | ------------------------------------------ | ------------- |
| **Graphics**   | **DirectDraw**, **Direct3D**, **assembly** | C++20, [SDL3](https://www.libsdl.org/)   |
| **Animation**  | Homemade `.ina` scripts                    | _unchanged_   |
| **Sound**      | **DirectSound**, mpglib                    | [miniaudio](https://miniaud.io/)     |
| **Controls**   | **DirectInput**                            | SDL3          |
| **Movement**   | A* algorithm                               | _unchanged_   |
| **Scenario**   | Homemade `.zfs` scripts                    | _unchanged_   |
| **Resources**  | Homemade `.zgp` archives                   | _unchanged_   |
| **Networking** | **DirectPlay**, PHP                        | _dropped_     |

PS: in the version ported in 2026, the various DirectX modules were replaced by portable open source libraries.
The rest of the code is more than 25 years old.

The **game** was developed with **Microsoft Visual C++ 6** and **DirectX 6** (then 8 for the controls and networking).
The various **editors** were developed with **Borland C++ Builder 3**.
Creating a video game required not just an engine, but also a whole set of tools, to which I devote a section further on.
Here again, if we go back to 1998, the range of affordable tools dedicated to making video games was limited.
[Unreal Engine](https://en.wikipedia.org/wiki/Unreal_Engine) cost a fortune and was limited to FPS games.
And [RPG Maker](https://en.wikipedia.org/wiki/RPG_Maker) did not support isometric 3D.

### A layered architecture

ZeGame's architecture is based on 3 layers (well, well, there they are again).
At the bottom, like a **DAO**, **DirectX** gives access to the graphics card, the sound card and the peripherals.
In the middle, the **engine** wraps these low-level APIs and exposes them as **services**.
At the very top sits the **game logic**, which **controls** characters, scenario and scripts.

The conductor of the orchestra is the [**game loop**](https://gameprogrammingpatterns.com/game-loop.html).
Here is a simplified version of the main function `MainLoop`, defined in
[ZeGameMain.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ZeGameMain.cpp#L418):

```cpp
void MainLoop()
{
    // 1. read the keyboard and the joypad
    DI->AnalyseKeys();
    // 2. manage the sound
    GameSoundManager->SoundEffectManage();
    // 3. run the scripts
    GOList->ScenarioManager();
    // 4. animate the hero and the other characters
    Hero->Update();
    LGP.Update();
    // 5. draw the scene
    ViewMap->AfficheViewCamera();
    // 6. display the new scene on screen
    DS->FlipSurfaces();
}
```

### Object-oriented programming

In Black Hell, I had only scratched the surface of objects with Turbo Pascal.
The C++ language allowed me to make use of the concepts of object-oriented programming (OOP): **inheritance** and **polymorphism**.

As for **inheritance**, the hero, the ogres and the scenery all inherit from the same parent class,
[GameObject](https://github.com/arey/zegame/blob/v1.75/sources/MapEditor/GameObject.h#L66). It holds what they have in common:
an identifier, a memory, states and a script.

[![Class diagram: Personnage, DecorsObjet and ScenarioObject inherit from GameObject, Personnage also inherits from PhysicObject, and PersoPNJ inherits from Personnage::largeur_600](diagramme-classes-gameobject.png)](diagramme-classes-gameobject.png)

Where a Java class has only one parent class, C++ accepts several. ZeGame takes advantage of this:
a [Personnage](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.h#L126) (French for "character") is both a game object driven by
scripts and a physical object with health points.

```cpp
class Personnage : public GameObject, public PhysicObject
```

It is convenient, but it comes at a price. Each parent class brings its own attributes:
a character thus ends up with two identifiers, `iObjectID` and `m_iPhysicID`.
ZeGame nevertheless avoids the infamous [**diamond problem**](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem), because `GameObject`
and `PhysicObject` have no common ancestor.

Since Java 8, the `default` methods of interfaces have allowed a form of multiple inheritance, but of behavior only, not of state.
For a character's health points, I would now use composition: it _has_ a physical body, rather than _being_ one.
**Favor composition over inheritance**:
the [Gang of Four](https://en.wikipedia.org/wiki/Design_Patterns) was already recommending it in 1994, but at the time, inheritance was king.

It is in the scripts that **polymorphism** is put to best use. Each action (playing a sound, creating a character, waiting...)
inherits from [TAction](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnActions.h#L32) and overrides the `PlayAction` method.
Here are three examples, in simplified form:

```cpp
// Play a sound
void TAction_SoundPlay::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    GameSoundEffectManager->playSoundFrom(iSoundID, posX, posY);
}

// Create a character
void TAction_PersosCreate::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    Personnage *pnj = new PersoPNJ(iPersoType);
    pnj->SetPosition(posX, posY);
    LGP.AddPerso(pnj);
}

// Remember an event
void TAction_GONewMemory::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    pGO->AddMemory(iMemoryID);
}
```

The game engine executes them without knowing which one it is dealing with:

```cpp
vActions[iPos]->PlayAction(RunningAction, pGO);
```

The same principle applies to files, read from disk or from memory, and to sounds in WAV or MP3 format.

### ZeGame's design patterns

ZeGame's code relies on several _design patterns_, four of them from the Gang of Four catalog. Here are five, with their equivalent in the Java world.

**Singleton.** Some classes must exist in only one copy:
the multiplayer server, the scenario manager or the force feedback manager.
They all inherit from the same template, [Singleton\<S\>](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/Singleton.h#L54), written in
September 2000 and based on an article by Scott Bilas, published the same year in the first volume of
[*Game Programming Gems*](https://gameenginegems.com/gemsdb/book.php?id=3) (bought in the US).
Its constructor even handles the case of multiple inheritance, where the address of the object seen as a `Singleton` may differ from its real address:

```cpp
int offset = (int)(S*)1 - (int)(Singleton<S>*)(S*)1;
ms_Singleton = (S*)((int)this + offset);
```

A needless precaution: my singletons never had any other parent class. In Reborn, a simple `static_cast` replaces this calculation.
In Java, I would write a single-value `enum`, as Joshua Bloch recommends in *Effective Java*, or I would let **Spring** handle it, since its _beans_
are singletons by default.

**Command.** These are the script actions seen above.
Each one is an object with a `PlayAction` method, which the engine stores in a list and executes when the time comes. In Java, `Runnable` comes to mind.

**[Flyweight](https://en.wikipedia.org/wiki/Flyweight_pattern).**
Ten vases can share [the same script](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnScript.cpp#L1292), loaded only once into
memory. Each vase only remembers [where it is in the script](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnScript.h#L115).
In simplified form:

```cpp
class TScript            // shared: a single copy per .zfs file
{
    std::vector<ScriptLine*> vScript[SCN_TRIGGER_MAX];   // conditions and actions
};

class TRunningScript     // specific to each vase: a few integers
{
    int  iNumScriptLine;   // script line
    int  iPosition;        // current action
    int  iFinalTimer;      // time to wait for before continuing
    bool bWaiting;         // waiting?
};
```

Java does the same with small integers: `Integer.valueOf(42)` always returns the same object.

**Strategy.**
The [AEtoile\<Heuristik\>](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FPath.h#L184) pathfinder, which I describe in detail further on,
accepts any way of estimating a distance. I coded two of them, with or without diagonal movement.
Where Java would use an interface, such as `Comparator` for sorting, C++ makes this choice at compile time, thanks to templates.

**[Event Queue](https://gameprogrammingpatterns.com/event-queue.html).** When the hero strikes a vase, he does not trigger the script himself:
he [sends an event](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L735), dropped into the vase's event list, and the vase
processes it on its next turn:

```cpp
CreateEvent(EVENTS_STATUS_DIRECT, EVENTS_TYPE_JOUEUR, SCN_TRIGGER_PLAYER_FRAPPER, decors);
```

So the hero does not need to know what the vase will do. This pattern is not in the Gang of Four book, but the idea is an old one:
Java 1.1 already had its [`EventQueue`](https://docs.oracle.com/javase/8/docs/api/java/awt/EventQueue.html) class, which dispatches clicks and
keystrokes to AWT interfaces. **Kafka** and **RabbitMQ** are built on the same principle today.

## Low-level programming

### A bit of assembly

With a resolution of 640x480 and a refresh rate of 33 frames per second, up to 10 million pixels per second had to be computed on a
Pentium II. For copying sprites, DirectDraw does the job very well.
But it [cannot blend colors](https://learn.microsoft.com/en-us/windows/win32/api/ddraw/nf-ddraw-idirectdrawsurface7-blt):
no shadows, no transparency. So I had to access the image memory directly and process the pixels one by one.
It was for these loops that I returned to **x86 assembly**, which I had already practiced in Black Hell, inspired by the demos of the _demomakers_.
The routines are grouped together in [DDLibAsm.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDLibAsm.cpp).

**Character shadows.** In the sprite image, a reserved color marks the shadow. Wherever it appears, the background is darkened by half:

```nasm
cmp  ax, TRANSLUENCECOLOR16   ; shadow pixel
jne  SkipNotShadow2
mov  AX, [EDI]                ; read the background pixel
shr  AX, 1                    ; halve red, green and blue...
and  AX, 0111101111101111b    ; ... without the colors spilling into each other
mov  [EDI], AX                ; write the pixel back
```

| ![Sprite of the hero and his black shadow on a hot pink background](ombre-1-sprite.png) | ![The hero copied onto the background, with an opaque black shadow](ombre-2-copie.png) | ![The hero on the background, with a shadow that lets the paving stones show through](ombre-3-resultat.png) |
| :---------------------------------------------------: | :--------------------------------------------------: | :--------------------------------------------------: |
|                  The original sprite                  |                     Copied as is                     |                   With the shadow                    |

_The hot pink background plays the role of the green screen in cinema: any pixel of this color is ignored when drawing._

ZeGame runs in 16-bit color, that is 65,536 colors, a common trade-off between quality and speed at the time.
Each pixel sets aside 5 bits for red, 6 for green and 5 for blue. A single shift therefore halves all three colors at once.
The mask clears the bits that have moved from one color to its neighbor. Take a pixel whose red is 21, green 43 and blue 13:

```text
              red    green   blue
start         10101  101011  01101    21, 43, 13
after shr     01010  110101  10110    10, 53, 22   green and blue wrong
mask          01111  011111  01111
after and     01010  010101  00110    10, 21,  6   the halves
```

**Transparency.** By default, the **smoke** from the locomotive is blended with the background by calculation, color by color. Here is the red:

```nasm
and   EAX, RMask       ; red of the sprite
and   EBX, RMask       ; red of the background
imul  EAX, alpha       ; sprite x opacity
imul  EBX, invAlpha    ; background x (255 - opacity)
add   EAX, EBX
sar   EAX, 8           ; divide by 256
and   EAX, RMask
```

This is a **weighted average**: the more opaque the smoke, the more its color wins over that of the background.
Take a red of 20 for the smoke, 8 for the background, and an opacity of 100 out of 255:

```text
smoke        20 x 100 = 2000
background    8 x 155 = 1240
sum                     3240
/ 256                     12    (12.66 truncated)
```

| ![Sprite of a cloud of black smoke on a hot pink background](fumee-1-sprite.png) | ![The smoke copied onto the background, fully opaque](fumee-2-copie.png) | ![The smoke blended with the background, which can be made out through it](fumee-3-transparence.png) |
| :---: | :---: | :---: |
| The original sprite | Copied as is | With transparency |

In Reborn, the x86 assembly is gone: it would not have run on an Apple Silicon Mac, on a phone or in a browser.
The shadow now fits in a single line of C++:

```cpp
return (background >> 1) & 0x007F7F7F;
```

With the mask adapted to 16 bits, this line would almost certainly have worked back in 1999.
The Visual C++ 6 compiler would probably have generated the same instructions as I did. But ever since Black Hell, I had kept a taste for assembly:
handling the processor's registers yourself, admit it, that's fun, isn't it?

### DirectX, module by module

Behind the name DirectX lie several APIs, each dedicated to one type of hardware.
They are built on [COM](https://en.wikipedia.org/wiki/Component_Object_Model), Microsoft's object model.
They are called from C++ through interfaces, a bit like in Java. ZeGame uses 5 of them. The following excerpts are simplified:
I have deliberately removed the error handling.

**DirectDraw: 2D display.** Each frame is composed off-screen.
[BltFast](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDlib.cpp#L1719) copies the sprites into it one by one, ignoring the pink background.
Once the frame is complete, [Flip](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDlib.cpp#L796) displays it all at once, without flicker:

```cpp
// Copy a sprite into the frame being prepared
backBuffer->BltFast(x, y, spriteSheet, &spriteRect, DDBLTFAST_WAIT | DDBLTFAST_SRCCOLORKEY);

// Display the finished frame
primary->Flip(NULL, DDFLIP_WAIT);
```

![Double buffering animation: on the left, sprites are added one by one to the frame being prepared; on the right, the screen shows the previous frame](directdraw-flip.gif)
_On the left, the frame being prepared. On the right, the player's screen. `Flip` swaps the two. The animation is greatly slowed down:
in the game, the swap happens on every frame._

**Direct3D: night.** In an isometric 2D game, 3D is used for effects.
To make night fall, [RenderFilter](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/D3DLib.cpp#L637) lays a translucent blue rectangle
over the whole screen:

```cpp
device->SetRenderState(D3DRENDERSTATE_ALPHABLENDENABLE, true);
device->SetRenderState(D3DRENDERSTATE_SRCBLEND,  D3DBLEND_SRCALPHA);
device->SetRenderState(D3DRENDERSTATE_DESTBLEND, D3DBLEND_INVSRCALPHA);
device->DrawPrimitive(D3DPT_TRIANGLESTRIP, D3DFVF_TLVERTEX, vScreenFilter, 4, NULL);
```

| ![A ZeGame map in broad daylight](nuit-1-jour.jpg) | ![The same map at night, covered with a blue veil](nuit-2-nuit.jpg) |
| :---: | :---: |
| Day | Night |

This is the same color blending as for the smoke, but handed over to Direct3D instead of assembly code.

**DirectSound: sound effects.** The farther a noise is from the hero, the quieter it is.
[playSound](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/SoundLib.cpp#L123) also adjusts the balance between the two speakers:

```cpp
pSoundFile->setPan(pan);             // left / right balance
pSoundFile->increaseVolume(volume);  // volume based on distance
pSoundFile->Play();
```

**DirectInput: controls.** No `keydown` events here.
On each iteration of the loop, [AnalyseKeys](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DIlib.cpp#L248) takes a snapshot of the
keyboard's 256 keys in a single call:

```cpp
pDIKeyBoard->GetDeviceState(256, (LPVOID) &Keys);
Key_UP    = KEYDOWN(DIK_UP, Keys);
Key_LCTRL = KEYDOWN(DIK_LCONTROL, Keys);   // strike
```

**DirectPlay: networking.** One player hosts the game, the others join it.
In March 2001, starting [the server](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MPServer.cpp#L62) took just a few lines:

```cpp
dpnAppDesc.dwFlags         = DPNSESSION_CLIENT_SERVER;
dpnAppDesc.guidApplication = g_guidZeGame;
dpnAppDesc.pwszSessionName = L"ZeGameSession";
m_pDPServer->Host(&dpnAppDesc, &pDP8AddrLocal, 1, NULL, NULL, NULL, 0);
```

## A few algorithms and one clever find

### Displaying the world with the painter's algorithm

ZeGame's isometric 3D is actually 2D: the **scenery** and the **characters** are **simple sprites**.
Nothing tells the graphics card which one is in front of the other.
If the hero is drawn after the fence, he appears in front of it; if he is drawn before, he appears behind it. So it is all a matter of order.

ZeGame applies the [**painter's algorithm**](https://en.wikipedia.org/wiki/Painter%27s_algorithm):
you paint the background first, then paint over it as you move toward the viewer.
On each frame, scenery and characters are placed in a list sorted by their vertical position on the screen, the
[TYBuffer](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.h#L287).
A `multimap` from the [STL](https://en.wikipedia.org/wiki/Standard_Template_Library) does all the work, since it keeps its elements sorted:

```cpp
std::multimap<int, sObjetAffichable> YFile;

YFile.insert(std::make_pair(cY, tObjetAffichable(pDecors)));
YFile.insert(std::make_pair(cY, tObjetAffichable(pPersos)));

// from the farthest to the nearest
for (iter = YFile.begin(); iter != YFile.end(); iter++)
    // display the object
```

Here is the scene drawn in slow motion. The white line shows the current vertical position, and the object being added is in yellow:

![Painter's algorithm animation: a white line moves down the screen, and the pigs, the fence and the characters appear from the farthest to the nearest](algorithme-peintre-animation.gif)

One trap remains: long objects. A diagonal fence takes up five tiles, but has only one position in the list.
Sorted as a single block, it ends up in front of the hero even though he is standing in front of it.
ZeGame therefore provides for cutting it into **vertical slices**, one per tile, each
[sorted separately](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.cpp#L1479):

| ![The hero is wrongly hidden by the fence](barriere-1-bloc.png) | ![The fence cut into five vertical slices of different colors](barriere-2-lamelles.png) | ![The hero is correctly displayed in front of the fence](barriere-3-tri.png) |
| :---: | :---: | :---: |
| Sorted as one block: the hero ends up behind | Cut into five slices | Sorted by slice: the hero is in front |

### Scrolling the ground without redrawing everything

The **camera follows the hero**, and the ground shifts by a few pixels on each frame.
Redrawing all the visible tiles 33 times per second would be pointless, because the ground changes very little from one frame to the next.

So ZeGame draws the ground **in advance**, in a grid of 16 blocks, each a quarter of a screen, kept in the graphics card's memory whenever
possible: this is the role of [TSolScroll](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.h#L230).
In 640x480, this buffer takes up about 2.5 MB.
On each frame, all that is left to do is copy the parts of the blocks visible on screen, then draw the scenery and characters on top.

When the screen gets close to the edge of the grid, the grid moves forward one step.
The blocks that are still useful are kept, and only the 4 new ones (in yellow) are drawn:

![Scrolling animation: the screen, outlined in blue, moves within a grid of 16 blocks, and 4 new yellow blocks appear on the right as it nears the edge](defilement-sol-animation.gif)

No pixels are moved to shift the grid: pointers are swapped. The column that leaves on the left is recycled on the right, ready to be redrawn.
Here is [Tab2Right](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.cpp#L1407), in simplified form:

```cpp
TabScreenX += BlocWidth;

// Circular shift to the left
for (int j = 0; j < 4; j++)
{
    DDSurface *Temp = TabBloc[0][j];
    for (int i = 0; i < 3; i++) TabBloc[i][j] = TabBloc[i+1][j];
    TabBloc[3][j] = Temp;
}

// Then redraw the edges
for (int u = 0; u < 4; u++) DrawBloc(3, u);
```

Four blocks amount to one screen's worth of surface.
Instead of redrawing that surface on every frame, the game now does so only about every 2 seconds when the hero walks to the right, and every
0.7 seconds when he runs.

### Finding a path with A*

An ogre wants to reach the hero, but a fence blocks the way. If he walks straight ahead, he bumps into it.
To get around it, ZeGame uses the famous [**A\***](https://en.wikipedia.org/wiki/A%2A_search_algorithm) algorithm (pronounced "A star"), coded in March 1999
in [FPath.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FPath.cpp#L142), with inspiration from
[Amit Patel's pages](https://theory.stanford.edu/~amitp/GameProgramming/). Remarkably,
he started them in 1997 and still keeps them up to date, nearly 30 years later.

The map is a grid of tiles, either free or occupied. The algorithm starts from the ogre and explores the tiles step by step.
To choose the next one, it adds up two numbers:

- **the distance already traveled** from the ogre: 10 per tile, 14 diagonally (an approximation of 10 × √2, without floating-point numbers);
- **an estimate of the remaining distance** to the hero, as if there were no obstacles.

The tile with the lowest total goes first. Here is the heart of the loop, in simplified form:

```cpp
while (!contOpen.empty())
{
    get_FirstNode(contOpen, N);      // the most promising tile
    contVisite.push_back(N);
    if (N.cN == B) break;            // We WON!

    // for each of the 8 neighboring tiles not yet known
    N2.gval = N.gval + cout;                 // distance already traveled
    N2.hval = heuristique.Dist(map, gc, B);  // estimate of the rest
    contOpen.push_back(N2);
    std::push_heap(contOpen.begin(), contOpen.end(), compGreater);
}
```

| ![Isometric grid with the ogre and the hero on green tiles, separated by obstacles on red tiles](astar-1-grille.png) | ![Around the ogre, the explored tiles in blue, bordered by the candidate tiles in yellow](astar-2-exploration.png) | ![The chosen path, in green, goes around the fence to the hero](astar-3-chemin.png) |
| :---: | :---: | :---: |
| The start, the goal and the obstacles | Explored (blue) and candidate (yellow) tiles | The chosen path |

And the same search in motion, tile by tile:

![A star algorithm animation: the exploration spreads tile by tile from the ogre to the hero](astar-animation.gif)

Here, exploring 42 tiles is enough to find the shortest path.
Without the estimate, we are back to [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm): same path, but 244 tiles to explore.
Graph algorithms actually caught up with me in 2017, with [Kruskal's](/en/2017/09/kruskal-algorithm-in-java-minimum-spanning-tree/).

In the game's scripts, all of this is hidden behind a simple instruction: `perso.MoveTo(3,3)`.

### Getting around a small obstacle

Against a wall, the rule is simple: the tile is occupied, the hero stops. Applied to a pebble or a mushroom, it quickly becomes annoying:
the player would get stuck over a few pixels.

For these small pieces of scenery, ZeGame therefore replaces the tile with a **circle**.
Before each step, it draws a segment in front of the hero's feet and checks whether its two ends fall inside the circle:

- **neither**: the way is clear;
- **both**: the obstacle is right in the middle, the hero stops;
- **only one**: the hero is just brushing against the obstacle. The game counts how many pixels it must shift him to get him clear of it.
  Up to 9 pixels, it shifts him and lets him carry on. Beyond that, it stops him.

Working out whether a point is inside a circle takes one line, thanks to **Pythagoras**:

```cpp
bool isInCircle(int cX, int cY, int rayon, int pX, int pY)
{
    int dx = pX - cX;
    int dy = pY - cY;
    return (sqrt(dx*dx + dy*dy) <= rayon);
}
```

The rest is in [DetectColis_DecorsCircle](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L1694), in simplified form:

```cpp
pt1 = isInCircle(cercleX, cercleY, rayon, x1, y1);
pt2 = isInCircle(cercleX, cercleY, rayon, x2, y2);

if (pt1 && pt2) return true;            // real collision
if (pt1 || pt2)
{
    // number of pixels to travel to leave the circle
    int result = nbPixel(cercleX, cercleY, rayon, x1, y1, x2, y2, peDirection, DX, DY);
    if (result > MAX_DECAL_PIXELS) return true;
    newPeX += DX;                       // shift the hero
    newPeY += DY;
}
return false;
```

In the first scene, the hero brushes against a mushroom and slides to the side. In the second, he hits it too close to the center and stops:

![Collision animation: the segment drawn in front of the hero's feet meets the circle of a mushroom](collision-cercle-animation.gif)

### Chaining animations

The hero walks, runs, jumps, strikes, dies. But he does not switch from one animation to another just anyhow.
Each character is actually a small [**state machine**](https://en.wikipedia.org/wiki/Finite-state_machine), and the allowed transitions are described...
in a text file.

![Animation of the hero going from standing still to walking, then running:right](enchainement-marche-course-animation.gif "From standing still to running. The current state is shown at the bottom, in French (marche: walk, course: run); the walk → run switch only happens on frames 0 or 7 of the cycle.")

For the hero, it is `Hero.ina`: 13 animations and 103 transitions. Each line says "from this state, on this frame, I can move to that other one":

```text
P:MARCHE1  F:COURSE1  A:7  B:7  I:COURSE1
P:MARCHE1  F:MEURT1   A:n  B:0  I:MEURT1
```

- `P` the starting state, `F` the target state, `I` the state actually adopted;
- `A` the frame of the cycle on which the switch is allowed, `B` the frame from which the next animation starts.

In these states, `MARCHE` means walk, `COURSE` run and `MEURT` die.
You can only go from walking to running on frame 0 or 7 of the cycle, one for each supporting leg.
As in real life, you do not start running in the middle of a step: you push off on one foot, and the other goes farther.
The two animations are then in almost the same pose, and the transition goes unnoticed. On the other hand, you can die at any time (`A:n`, "any frame").

On each iteration of the loop, [Fut2PresEtat](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L491) compares the desired state
with the current one and picks the right transition. Turning, making a U-turn, stopping dead after a run:
everything is driven by these few lines of data, without recompiling a single line of C++.

### Script engine

A vase that shatters and releases a dwarf, a robot that hits back, a locomotive that smokes, an owl that hoots from time to time:
none of this is hard-coded in the game. These behaviors are described in `.zfs` text files, which the **script engine** reads and executes.
This makes it possible to come up with a new encounter, or to adjust its pace, without recompiling the game.

Today, we would call it a [**DSL**](https://en.wikipedia.org/wiki/Domain-specific_language) (_Domain-Specific Language_):
a small language dedicated to a single domain.
ZeGame's is used for scripting scenarios, and is reminiscent of [**Gherkin**](https://cucumber.io/docs/gherkin/reference/), Cucumber's language, with its
_Given / When / Then_. Each script line answers three questions:

- **When?** (_When_) The trigger: the hero strikes the object, a character enters an area...
- **Under what conditions?** (_Given_) What the object has kept in memory, chance, elapsed time...
- **To do what?** (_Then_) The actions to chain: changing animation, creating a character, playing a sound...

Here are two lines from the [VaseKiSeBrise2.zfs](https://github.com/arey/zegame/blob/v1.75/docs/gamedoc/zegame/World/VaseKiSeBrise2.zfs) script
("the vase that shatters"). The first reacts to the first blow, the second to the next one:

```text
Trigger    = PLAYER_FRAPPER
Conditions = { DontKnow(FRAPPE_PAR_LE_HERO) }
Actions    = { NewState(BRISE2)! & WaitEnd(0) &
               CreateNPC(NAINRENEGAT1, 0.7, 0.5, offset, MISTER_LE_RENEGAT) & NewMemory(FRAPPE_PAR_LE_HERO) }

Trigger    = PLAYER_FRAPPER
Conditions = { Know(FRAPPE_PAR_LE_HERO) }
Actions    = { NewState(MISTER_LE_RENEGAT, MEURT1) & Sleep(3000) &
               DeleteNPC(MISTER_LE_RENEGAT) & Sleep(200) &
               NewState(REBUILD1) & DelMemory(FRAPPE_PAR_LE_HERO) }
```

On the first blow, the vase shatters. `WaitEnd(0)` waits for the end of this animation, flagged by the `!`, then a renegade dwarf appears.
The vase remembers that it has been struck (`FRAPPE_PAR_LE_HERO`, "struck by the hero").
On the second blow, the dwarf dies, `Sleep(3000)` waits 3 seconds, the body disappears and the vase rebuilds itself, ready to start over.
The language is even bilingual: `CreateNPC` can also be written `CreerPerso`, and `Sleep`, `Dormir`.

![Vase script animation: the hero shatters the vase, a dwarf comes out, and the current action is highlighted in the list of actions](script-vase-animation.gif)

One difficulty remains: how do you wait without freezing the game, which has to keep displaying its 33 frames per second?
The solution is a homemade find, and probably the piece of code I am most proud of.
Each running script remembers the number of the action where it stopped.
On each iteration of the game loop, [ScriptsManager](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/GameObject.cpp#L310) picks it up from
there, runs the actions one after another, and hands back control as soon as one of them asks to wait. In simplified form:

```cpp
// For each running script of the object
do
{
    scriptLine->ExecuteAction(running->iPosition, *running, this);
    if (!running->bWaiting) running->iPosition++;   // next action
}
while (!running->bWaiting && running->iPosition < nbTotalActions);
```

So [Sleep](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnActions.cpp#L591) does not sleep:
it notes the wake-up time, then compares it with the game clock on each pass.

```cpp
void TAction_Sleep::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    if (!RunningAction.bWaiting)      // first pass
        RunningAction.iFinalTimer = GameHistory->GetTime() + riSleepTime->random();

    RunningAction.bWaiting = (RunningAction.iFinalTimer >= GameHistory->GetTime());
}
```

Several scripts thus make progress at the same time, without creating a single thread.
Without knowing it, I had reinvented the principle of [**coroutines**](https://en.wikipedia.org/wiki/Coroutine), which today can be found behind
`async/await` in C# or JavaScript.

## The tooling

A game engine is useless without **content**.
Yet no commercial software could produce **scenery**, **animations** and **maps** in ZeGame's format.
So I developed **4 tools** with Borland C++ Builder, released with their documentation in a development kit in October 2000.
The simplest way to introduce them is to follow an image, from its creation all the way into the game.

### From drawing to scenery

Jojotonic modeled his scenery and characters in **3D Studio Max**, then touched them up in **Photoshop** and [**Pro Motion**](https://www.cosmigo.com/).
The resulting image is flat: nothing tells the game where it touches the ground, or whether you can walk on it.

That is the job of the **Tile Editor**.
You place the image on an isometric grid, select the diamonds it occupies on the ground, then specify for each one the height, the terrain type and
the collision handling:

![Tile Editor window: a wall placed on an isometric grid, with its terrain and collision properties](tile-editor.jpg)

### Bringing characters to life

Each animation is rendered from 8 angles, one per direction. The **Anim Editor** assembles these images into one large sprite sheet.
The one for running has 128 of them, 16 per direction:

![Two rows of sprites of the hero running, on a hot pink background](planche-sprites-course.png)
_An excerpt from the sheet: the 16 frames of the run to the left, then the start of the next direction. The pink background is never displayed in the game._

You then position, frame by frame, the foot area and the center of gravity, which keeps the hero from jolting when he goes from walking to running:

![Anim Editor window: a frame of the hero running, the list of animations and the script editor](anim-editor.jpg)

At the bottom left, you can see the `.ina` script that describes the allowed transitions between two animations.
In the documentation, I myself described this editor as "_complex (and especially not very user-friendly)_".

### Building a map

The **Map Editor** displays the map in the same isometric view as the game.
You choose a ground tile or a piece of scenery from a palette, click, and it is placed.
The diamonds turn red if the spot is already taken:

![Map Editor window: the map in isometric view, surrounded by the scenery and tool palettes](map-editor.jpg)

This is also where you link an object to its script. Here you can recognize the vase from the previous section, with `VaseKiSeBrise2`:

![Properties of the vase in the Map Editor, with the VaseKiSeBrise2 script attached](map-editor-script-vase.jpg)

### Packaging everything

Images, sounds, maps and scripts add up to a multitude of small files.
**BuildPakFile** bundles them into a few `.zgp` archives (a proprietary format, _zegame package_), based on a configuration file:

```ini
[FILTER_0]
Type      = FOLDER
Folder    = Tiles\
Recursive = Yes
FilterIN  = bmp, dec, LiD
```

On the game side, the code that loads an image or a sound does not know where it comes from.
The [fopenFV](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FileVirtual.cpp#L282) function looks for the file in the archives and on
disk, in the chosen order, then returns an object that is always read in the same way. This is the principle of a **virtual file system**.

Games of the time were fond of them, starting with [*Quake*](https://en.wikipedia.org/wiki/Quake_(video_game)) and its `.pak` files.
My code gives the influence away, by the way:
the method that searches the `.zgp` files is called [IsInPakFiles](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FileManager.h#L52).
In Java, the same idea can be found in [**Apache Commons VFS**](https://commons.apache.org/proper/commons-vfs/filesystems.html), which reads a
disk, a zip file or an FTP server in the same way, and in the JDK, whose
[`jdk.zipfs`](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.zipfs/module-summary.html) module opens a JAR like a directory.

Looking back, these tools took me almost as much work as the game itself. The map editor has even had its own revival:
it is built into Reborn.

## 25 years later

### Unfinished projects

Going through the code, you come across projects that had barely been started. Ideas were plentiful. But many were left as they were.
They contribute to the feeling of an unfinished game.

**The physics engine.** At the end of August 2000, I laid the foundations for modeling the world with a few laws of physics.
Each [PhysicObject](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PhysicObject.h#L34) has a mass in grams and a volume in cubic
meters.
[Projectiles](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PhysicProjectileObject.h#L33) (arrows, spears, bullets and even missiles) add
air resistance:

```cpp
float m_fWeight;         // Mass of the object (in grams)
float m_fVolume;         // Volume of the object at rest (in cubic meters)
float m_fAirResistance;  // Air resistance (grams/meter/sec)
```

All that was missing was... putting it to use: no calculation uses these values. On startup, the game looks for a `Projectile.cfg` file that was never shipped.
Only the health points, labeled "temporary variables", were ever used.

**The other planned projects:**

- **Combat**: the ogre takes the blows, but never returns them. Yet his attack animation existed.
- **Weather**: fog and a `METEO` script trigger are in place, but never activated.
- **Saving**: the load function boils down to a comment. And no function to save the state of the world was ever coded.
- **Multiplayer**: players connect and see each other's nicknames, without ever being able to meet in the game.

### Revival

Before writing this post, I had fun resurrecting the game I had developed at the time on a Pentium II running Windows 98.

The port to **macOS**, **Windows 11**, **Linux**, **Android** and even the browser with [**WebAssembly**](https://webassembly.org/) was done by
[Claude Code](https://claude.com/product/claude-code).
In one afternoon, it migrated the C++98 and DirectX 6 code to C++20, SDL3 and [CMake](https://cmake.org/).
Three days after the work began, the game was running on all these platforms.
Without generative AI, I would never have embarked on this laborious revival.
You can see the result at [arey.github.io/zegame-reborn](https://arey.github.io/zegame-reborn/). I invite you to try this WebAssembly version, just for fun.

And for those who would rather watch, here is the game on video:

{{< youtube sCzX8ktiyTU >}}

## Conclusion

Unlike Black Hell, I was never able to finish ZeGame the way I would have liked.
After two years of very active development, I was running out of steam.
In April 2001, I wrote it myself on the [game's website](https://arey.github.io/zegame/news.html), in French: "_a sign of the sad (sniff...)
slowing down of ZeGame_".
The amount of work was colossal for a single developer, and Jojotonic was no longer as available to bring new graphics and new
ideas.

Yet I have no regrets: I really loved that time. Developing a game is a wonderful school.
You sharpen your programming skills and get to try your hand at everything: algorithms, optimization, graphics, sound, networking, architecture, tooling...
ZeGame also opened the door to my internship at Microids.

More than two decades later, going through this code made me smile. Clean Code practices were not applied:
no unit tests, never-ending classes, comments that paraphrase the code... The art of writing quality code has changed, and that is a good thing.
Reborn, for its part, has more than 120 automated tests.

In April 2001, the `ZeGame.txt` file of the last version looked ahead like this:

> Finally, it would become a good CRPG like daggerfall, ultima or baldur's gate with actions like in zelda or revenant, so see you soon ... in 14 years maybe.

It ended up taking 25. In Reborn, the ogres finally hit back. The physics engine, however, is still waiting. A 3D version (with Claude Fable?)
would be tempting: see you in 14 years, maybe.

And you, what old project is sleeping deep in your hard drives? Tell me about it in the comments. With generative AI, it may be the right time to wake it up.

![Ink sketch of a young hero with a dark gaze and a dwarf wearing a hat](croquis-heros-nain.jpg)
_A young hero and a dwarf, sketched by Jojotonic. © Joël Mouclier_
