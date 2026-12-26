---
author: Antoine Rey
categories:
  - experience-report
usePageBundles: true
date: "2019-02-11T16:27:37+00:00"
toc: true
thumbnail: 2019-02-Black-Hell-Ecran-accueil.png
summary: |-
  For this first article of 2019, I invite you on a **trip back in time**, with more personal content.
  I recently had dinner with my old friend Nicolas Lidzborski, who works at Google in the US and whom I had not seen for about ten years.
  As at any reunion, we reminisced about high school, its teachers and its computer club.
  In his teenage bedroom, Nicolas had found an illustration we had made during the 1996
  **[Soft la Nuit contest](ftp://shamash.lpi.ac-poitiers.fr/pub/soft-qui-peut/sqp.txt)** ("Software by Night"),
  a 24-hour marathon during which 20 teams of 4 young people had to develop a piece of software.
  And yes, my first **hackathon** is starting to show its age.
  To qualify, we had to present personal projects.
  My [Black Hell video game](https://github.com/arey/black-hell) was one of them.
  Out of curiosity, and with a touch of nostalgia, I went looking for a floppy disk backup.
  I dug out both the source code and the binary. And, surprise: with the [DOSBox](https://www.dosbox.com/) emulator,
  I managed to get it running on both Windows 10 and macOS.

  ![Screenshot of the Black Hell game in single-player mode with the Silicium aircraft](/2019/02/black-hell-mon-premier-jeu-video/2019-02-Black-Hell-Screenshot-1-player.png)
tags:
  - assembleur
  - turbo-pascal
title: 'Black Hell: my first video game'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2019/02/black-hell-my-first-video-game/

---
![Home screen of the Black Hell video game:left](2019-02-Black-Hell-Ecran-accueil.png)
For this first article of 2019, I invite you on a **trip back in time**, with more personal content.

I recently had dinner with my old friend Nicolas Lidzborski, who works at Google in the US and whom I had not seen for about ten years.
As at any reunion, we reminisced about high school, its teachers and its computer club.
In his teenage bedroom, Nicolas had found an illustration we had made during the 1996
[Soft la Nuit contest](ftp://shamash.lpi.ac-poitiers.fr/pub/soft-qui-peut/sqp.txt) ("Software by Night"),
a 24-hour marathon during which 20 teams of 4 young people had to develop a piece of software.
And yes, my first hackathon is starting to show its age. To qualify, we had to present personal projects.
My [Black Hell video game](https://github.com/arey/black-hell) was one of them.
Out of curiosity, and with a touch of nostalgia, I went looking for a floppy disk backup. I dug out both the source code and the binary.
And, surprise: with the [DOSBox](https://www.dosbox.com/) emulator, I managed to get it running on both Windows 10 and macOS.

## Introducing the game

Black Hell is a shoot 'em up, or rather 2 **shoot 'em ups**: the single-player mode and the 2-player mode (on the same screen) have nothing in common.

In the tradition of Xenon 2, the **single-player version** puts you at the controls of a fighter aircraft named "Silicium" (French for silicon).
You have to eliminate ships and avoid mines before you can destroy the final Big Boss.
The terrain in the background moves forward with vertical scrolling. 5 keys are needed: the arrow keys to move and Ctrl to fire.

![Screenshot of the Black Hell game in single-player mode with the Silicium aircraft](2019-02-Black-Hell-Screenshot-1-player.png)

{{< youtube U3kRiEbFpLQ >}}

A game in single-player mode

In **2-player mode**, each player chooses one of the 3 ships on offer. They then enter an arena for a fight to the death.
To move around the whole screen and aim at their opponent, the ships can rotate through 360 degrees.
Power-ups to collect spice up the games: double speed, healing, temporary invincibility, double cannon, bomb...

![Screenshot of the Black Hell game in 2-player mode in the arena](2019-02-Black-Hell-Screenshot-2-players.png)

For those who want to see what this mode looks like without having to install DOSBox or dust off their old 486,
I have published a [video of a 2-player game on YouTube](https://www.youtube.com/watch?v=SJDJsffxfbU&t=18s).

{{< youtube SJDJsffxfbU >}}

A game in 2-player mode

## Technical specifications

This game was developed in **Turbo Pascal 6**. Many interrupt handling and code optimization routines are written in **x86 assembly**.  
The game weighs in at 2.7 MB. It can be compressed into a **ZIP archive of less than 1 MB**, which meant it could be distributed on a 1.44 MB floppy disk.  
The takeoff video N1PLAIN.FLX alone weighs 1.2 MB.

To run the game, I use [DOSBox](https://www.dosbox.com/).  
The instructions are given in the [`README.MD`](https://github.com/arey/black-hell/blob/master/README.MD).

## Graphics

To create a game, you need code, but also graphics assets.  
At the time, there was no Internet where you could find a ready-to-use image library.  
The ships were modeled in 3D with the 3D Studio software. The textures and some of the sprites were drawn pixel by pixel with
[Deluxe Paint Animation](https://en.wikipedia.org/wiki/Deluxe_Paint_Animation).
As for the landscapes, they were created with [VistaPro](https://en.wikipedia.org/wiki/VistaPro).

The VGA resolution of 320x200 pixels with 256 colors meant that all the backgrounds and sprites had to share the same color palette.
That is why, in the game binaries, the image files (`.IMA`) and the palette files (`.PAL` and `.COD`) are separate.

The options screen is the only screen in the game that supports SVGA (640x480).
For people without a compatible video card, a command-line option (`BH.EXE -VGA`) made it possible to downgrade it to VGA.

![Animation of the home base in the Black Hell game (VGA 320x200 pixels)](2019-02-Black-Hell-Base-de-départ.gif)

Each game starts with a computer-generated animation showing the Silicium taking off from its base. This animation is encoded in the `N1PLAIN.FLX` file.

## A bit of code

Going through the **4,319 lines** of Black Hell source code, I came across some fond memories. Here is a selection.

Switching the MS-DOS ASCII window to **320x200 VGA mode** with **256 colors** requires triggering **BIOS interrupt 10h with 13h in the AX register**.  
These 2 lines of assembly code appear several times:

```pascal
ASM
 MOV AX,13h
 INT 10h
END;
```

Note in passing how simple the interoperability between Pascal and assembly is, thanks to the ASM code block.

VGA mode is relatively simple to program: you directly access the video card's memory through a pointer located at **address $A000:0000h**
(segment:offset with segment\*16 + offset = physical address). A pixel is represented by a single byte (256 colors).
The memory size is 320 x 200 x 1 = **64,000 bytes**.

In the Pascal code, you find this byte array (type Virtual) as well as a pointer to the video memory address (variable Screen):

```pascal
TYPE VirtualPtr=^Virtual;
     Virtual=ARRAY[0..63999] of BYTE;

VAR Player1,Player2 : VirtualPtr;
    Spr,Decors : VirtualPtr;
    Screen  : Virtual ABSOLUTE $A000:0;
```

The main game loop consists of handling the keys, calculating the position of the ships, detecting collisions, scrolling the background,
then displaying everything on screen. The image displayed on screen is computed in the memory space referenced by the `Spr` pointer.  
Before copying `Spr` to the video card, you have to wait until the monitor has finished displaying the previous image, to avoid unpleasant screen tearing.

**CRT screens** use electron guns to display pixels. The electron beam moves from left to right and from top to bottom.  
The **VBL signal** indicates that the beam has reached the bottom of the screen and is returning to the top.
The **HBL signal** indicates that the beam has reached the end of the line and is coming back to the start of the next line.  
The game code **synchronizes with the screen refresh between 2 image copies**:

```pascal
PROCEDURE Synchro;ASSEMBLER;
LABEL Attend_VBL;
LABEL Attend_fin_HBL;
ASM
  mov DX,$3DA
  Attend_VBL:
  IN AL,DX
  AND AL,8
  jz Attend_VBL
  Mov DX,$3DA
  Attend_fin_HBL:
  IN AL,DX
  AND AL,1
  jnz Attend_fin_HBL
END;

Synchro;
MOVE(Spr^,Screen,64000);
```

The **color palette** fits in **768 bytes** (3 x 256). A color is represented by 3 bytes corresponding to the RGB primaries.

Changing the video card's palette takes more instructions:

```pascal
VAR Palette: ARRAY[0..767] of BYTE;
DecodPal(s,Palette);
ASM
    MOV AX,1012h
    XOR BX,BX
    MOV CX,256
    MOV DX,Seg Palette
    MOV ES,DX
    MOV DX,Offset Palette
    INT 10h
 END;
```

To display the home screen, the menus or the help, **VGA mode** is fine.
However, to create animations, many video games used an undocumented VGA mode popularized by Michael Abrash:
the famous **[Mode X](https://en.wikipedia.org/wiki/Mode_X)**. This mode makes double buffering possible. Black Hell is no exception to the rule:

```pascal
PROCEDURE INITMODX;ASSEMBLER;
ASM
   MOV AX,13h
   INT 10h

   MOV DX,3C4h                  { TS                                       }
   MOV AL,4
   OUT DX,AL
   INC DX
   IN AL,DX
   AND AL,0F7h
   OR AL,4h                     { Disables Chain 4 mode                    }
   OUT DX,AL

   DEC DX                       { Clears the 4 graphics pages              }
   MOV AX,0F02h
   OUT DX,AX
   MOV AX,0A000h
   MOV ES,AX
   XOR DI,DI
   XOR AX,AX
   MOV CX,0FFFFh
   CLD
   REP STOSW

   MOV DX,3D4h                  { CRTC                                     }
   MOV AL,14h
   OUT DX,AL
   INC DX
   IN AL,DX
   AND AL,0BFh                  {  doubleword bit 6 set to 0               }
   OUT DX,AL
   DEC DX
   MOV AL,17h
   OUT DX,AL
   INC DX
   IN AL,DX
   OR AL,40h                    { bit 6 set to 1                           }
   OUT DX,AL

   MOV FPAGE,0;
END;
```

DOS was not designed to use more than 1 MB of RAM. And only the first 640 KB of conventional memory could be used by applications.  
To load its images, Black Hell requires 1 MB of memory. It therefore relies on **extended memory**, known as **XMS** (Extended Memory Specification):

```pascal
VAR  XMSDrv     : POINTER;
     XRegs      : XREGISTERS;

PROCEDURE XMS_INIT;
{ Checks that XMS is installed }
BEGIN
  XMSExists:=false;
  WITH Regs DO
   BEGIN
    AX:=$4300;
    Intr($2F,regs);
    if Regs.al = $80 then
     Begin
      { Copies the entry point address of the XMS driver }
      AX:=$4310;
      Intr($2F,regs);
      XMSDrv:=Ptr(ES,BX);
      XMSExists:=true;
      { Determines the size of the available extended memory }
      Xregs.AX:=$0800;
      XmsCall(XRegs);
      XMF:=Xregs.AX;
      XML:=Xregs.DX;
     End;
  END;
  If (not XmsExists) or (XML<1024) then
     BEGIN
        ClrScr;
        If not XmsExists then Write('Xms unavailable ...')
        Else Write(XmF,' KB of XMS free and at least 1024 are needed ...');
        Halt;
     END;
END;
```

**Keystroke** detection goes through **PORT 60h** and the keyboard controller codes
(`Haut`, `Bas`, `Gauche` and `Droite` mean up, down, left and right):

```pascal
CASE PORT[$60] Of
  72 : Haut:=True;
  80 : Bas:=True;
  75 : Gauche:=True;
  77 : Droite:=True;
END
```

You can even find cheat codes to become invulnerable and debug the game more easily (I will let you work out which key does it):

```pascal
CONST TI = 23;
If Inv and alt then If not Invulnerable then Invulnerable:=True Else Invulnerable:=False;
```

The fade-out effect at the end of the game is implemented by successively reloading the graphics palette.
Between each reload, the RGB components are decremented by 1, so as to gradually reach the 0 of black:

```pascal
PROCEDURE FADE_OUT;
Var CoulMax : Byte;
BEGIN
 CoulMax:=63;
 REPEAT
   For i:=0 to 767 do
    BEGIN
      j:=Palette[i];
      If j>0 then Dec(j);
      Palette[i]:=j;
    END;
   Synchro;
   SetPal('',3);
   Dec(CoulMAx);
 UNTIL CoulMax=0;
END;
```

Turbo Pascal comes with no API for manipulating or loading images.
To read files in GIF, JPG or PCX format, you had to implement the decompression algorithm by hand.
As I did not have their specifications, I used a very naive compression / decompression algorithm,
not very efficient, but which must have saved a few hundred KB in total. I will let you be the judge:

```pascal
Decompact('N1Alien.ima',1);

PROCEDURE DECOMPACT(Ne:String;Num:Word);
VAR Nb : WORD;
    Color : BYTE;
BEGIN
   Total:=0;
   Assign(f,ne);
   Reset(f);
   BEGIN
    REPEAT
      Read(f,Ch);
      Read(f,ch2);
      Nb:=Ord(ch);
      Color:=Ord(ch2);
      i:=0;
      REPEAT
        CASE Num OF
           0 : Spr^[Total+i]:=Color;
           1 : Player1^[Total+i]:=Color;
           2 : Player2^[Total+i]:=Color;
           3 : Decors^[Total+i]:=color;
        END;
        if nb>i then inc(i);
      UNTIL (i=nb);
    Inc(Total,nb);
    UNTIL Total>=64000;
    Close(f);
   END;
end;
```

At the time, there was no Direct3D or OpenGL. The **drop shadow** under the ships is generated by hand by the following routine:

```pascal
PROCEDURE Shadow;
VAR Plus : WORD;
    D0001 : BYTE;
    OmbX,OmbY : INTEGER;

BEGIN
  If (SprP1>=0) and (SprP1<=4) then BEGIN Plus:=0;D0001:=0; END
  Else If (SprP1>=5) and (SprP1<=9) then BEGIN Plus:=11200;D0001:=5; END
  Else BEGIN Plus:=22400;D0001:=10; END;
  For u:=1 to 27 do For v:=1 to 17 do
  If Decors^[320*(v shl 1)+(u shl 1)+((SprP1-D0001)*54)+Plus]<>0 then
   BEGIN
    If Yp1+17>=100 then OmbY:=((100-Yp1+48) shr 2);
    If Yp1+17<100 then  OmbY:=((200-Yp1-48) shr 2);
    If Xp1+27>=160 then OmbX:=48-(Xp1 shr 2);
    If Xp1+27<160 then OmbX:=((200-Xp1) shr 2);
    READPIXEL(Xp1+OmbX+u,Yp1+OmbY+v);
    PUTPIXEL(Xp1+OmbX+u,Yp1+OmbY+v,ShadNiv1[CoulRead]);
   END;
END;
```

At the start of the game, for optimization purposes, **the sine and cosine tables are precomputed**:

```pascal
For i:=1 to 360 do Sinus[i]:=Trunc(Round(Sin(i*Pi/180)*1024));
For i:=1 to 360 do Cosinus[i]:=Trunc(Round(Cos(i*Pi/180)*1024));
```

To calculate the trajectories of the ships, I had to ask my 11th-grade math teacher for the formula of the **2-dimensional rotation matrix**,
a formula you were normally only taught in the final year of high school:

```pascal

{ Rotation around the Z axis }
RotX:=((Play1.Circle[1]*Cosinus[Play1.Circle[3]*23+1]) shr 10) - ((Play1.Circle[2]*Sinus[Play1.Circle[3]*23+1]) shr 10);
RotY:=((Play1.Circle[1]*Sinus[Play1.Circle[3]*23+1]) shr 10 ) + ((Play1.Circle[2]*Cosinus[Play1.Circle[3]*23+1]) shr 10);

ScrY:=(RotY shl 6) div 45;
ScrX:=(RotX shl 6) div 45;

ScrY:=Play1.Cy+ScrY+Play1.Circle[5];
ScrX:=Play1.Cx+ScrX+Play1.Circle[4];
If (ScrX>0) and (ScrX<314) and (ScrY>0) and (ScrY<149) then
PutSprAt(10,122,14,126,ScrX+3,ScrY+3,3);
```

Playing with 2 people on the same screen is fun. Having the controls on the same keyboard, a bit less so.
So I had added **[joystick support](http://vitaly_filatov.tripod.com/ng/asm/asm_026.11.html)** for the second player:

```pascal
VAR j1b1,j1b2 : BYTE;
    joyX,JoyY : WORD;

PROCEDURE JOYBOUTCOOR;ASSEMBLER;
ASM
  MOV AH,84h
  MOV DX,1
  INT 15h
  MOV JoyX,AX
  MOV JoyY,BX
END;

PROCEDURE JOYKEYB;
BEGIN
 CASE JoyX OF
       5,4 : Play2.Gauche:=True;
   152,153 : Play2.Droite:=True;
        78 : BEGIN Play2.Gauche:=False;Play2.Droite:=False; END;
 END;
 CASE JoyY OF
         4 : Play2.Haut:=True;
   166,168 : Play2.Bas:=True;
        85 : BEGIN Play2.Haut:=False;Play2.Bas:=False; END;
 END;
END;
```

## Conclusion

Many people **discover programming** through **video game development**. I am one of them.
And it is not without pride that I rediscovered my first game for the general public.
Note that, at the time, I was already distributing it with its source code.

In 1995, the Internet was in its infancy. To **learn**, there were indeed a few chats and forums accessible via **BBS** and **Minitel** sites
(Minitel was the French online service that predated the Web).
In 10th grade, I was lucky enough to have a computer science **teacher** who taught me Turbo Pascal (a nod to Monsieur Canal).
I learned assembly from a paperback **book** and system programming from the famous
[Bible PC by Michael Tischer](https://www.amazon.fr/BIBLE-PC-PROGRAMMATION-SYSTEME/dp/2742901442) (published in English as "PC Intern: System Programming").
My coder **friends** Patrick and Nicolas also taught me a lot.

It feels somewhat strange to [publish on GitHub](https://github.com/arey/black-hell) code written 24 years ago, but why not?
I can be fairly sure of finding it again in 20 years for my grandchildren.  
To conclude this post, my proudest moment was when my youngest son, aged 5, asked me to swap his game of Mario Kart for a game of Black Hell.
**Long live retrogaming!**

Just for fun, here are a few souvenirs from another century:

![Souvenir of the Soft La Nuit team, creator of the Black Hell game](2019-02-Black-Hell-Soft-La-Nuit-2.gif)

![Souvenir of the Soft La Nuit team, creator of the Black Hell game](2019-02-Black-Hell-Soft-La-Nuit-3.jpeg)

![Souvenir of the Soft La Nuit team, creator of the Black Hell game](2019-02-Black-Hell-Soft-La-Nuit-1.png)

![Souvenir of the Soft La Nuit team, creator of the Black Hell game](2019-02-Black-Hell-Soft-La-Nuit-4.jpg)

## Postscript

December 2026: no need to install DOSBox any more, Black Hell can now be played **[in your browser](https://arey.github.io/black-hell/)**.
It really is the `BH.EXE` from 1995 that runs, without recompilation, thanks to [js-dos](https://js-dos.com/), a version of DOSBox compiled to **WebAssembly**.
You will need a keyboard.
