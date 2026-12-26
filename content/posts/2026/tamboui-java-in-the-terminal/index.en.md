---
title: "TamboUI: Java in the terminal"
date: "2026-05-02T10:00:00+02:00"
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/05/tamboui-java-in-the-terminal/
author: Antoine Rey
categories:
  - conference
tags:
  - devoxx
  - java
  - tamboui
  - graalvm
  - jbang
  - jreleaser
  - tui
usePageBundles: true
featureImage: speakers.jpeg
featureImageAlt: "Cédric Champeau and Max Rydahl Andersen on stage at Devoxx France 2026"
thumbnail: logo/logo-devoxx-france-2026.webp
toc: true
summary: |-
  At the **Devoxx France 2026** conference, I attended a talk that came straight from a comet:
  the presentation of **[TamboUI](https://tamboui.dev/)** (pronounced like the French word "**tambouille**", slang for home cooking),
  a brand new Java framework dedicated to **user interfaces in the terminal** (*Terminal User Interface* or TUI,
  formerly known as *Text-based User Interface*).
  
  Behind this fun name are two heavyweights of the Java ecosystem: **Cédric Champeau** (long-time lead of **Gradle**,
  now on the **Micronaut** and **GraalVM** teams at Oracle) and **Max Rydahl Andersen**
  (creator of **JBang**, co-lead of the **Quarkus** project at Red Hat). In other words, the project has a serious
  pedigree.
  
  This article covers the **motivations**, the **architecture** and the **APIs** of TamboUI.

  ![Cédric Champeau and Max Rydahl Andersen on stage at Devoxx France 2026](/2026/05/tamboui-java-in-the-terminal/speakers.jpeg)
---

Conference: [Devoxx France 2026](https://www.devoxx.fr/)<br>
Date: April 22, 2026<br>
Speakers: Cédric Champeau (Oracle) and Max Rydahl Andersen (IBM / Red Hat)<br>
Format: Conference talk (45 min)<br>
Website: [tamboui.dev](https://tamboui.dev/)<br>
Materials: [slides](https://tamboui.github.io/devoxx-france-2026/) / [YouTube replay](https://www.youtube.com/watch?v=lVwpiSVBFZw)

At the **Devoxx France 2026** conference, I attended a talk that came straight from a comet:
the presentation of **[TamboUI](https://tamboui.dev/)** (pronounced the French way, like "**tambouille**", slang for home cooking),
a brand new Java framework dedicated to **user interfaces in the terminal** (*Terminal User Interface* or TUI,
formerly known as *Text-based User Interface*).
Behind this fun name are two heavyweights of the Java ecosystem: **Cédric Champeau** (long-time lead of **Gradle**,
now on the **Micronaut** and **GraalVM** teams at Oracle) and **Max Rydahl Andersen**
(creator of **JBang**, co-lead of the **Quarkus** project at Red Hat). In other words, the project has a serious
pedigree.
This article covers the **motivations**, the **architecture** and the **APIs** of TamboUI.

![TamboUI logo](tamboui-logo.svg)

## Why a new TUI framework in 2026?

In 2026, agentic tools have put the **terminal** back in the spotlight.
Who remembers the [Norton Commander](https://en.wikipedia.org/wiki/Norton_Commander) file manager running
on MS-DOS?
The star application of 2025, namely **Claude Code**, relies on the JavaScript library
**[React Ink](https://github.com/vadimdemedes/ink)**. **Codex CLI**, for its part, has moved to Ratatui. More broadly, TUIs are proliferating:
**[Ratatui](https://ratatui.rs/)** in Rust, **[Bubble Tea](https://github.com/charmbracelet/bubbletea/)** and
**[Charm](https://charm.land/)** in Go, **[Rich](https://github.com/textualize/rich)** and
**[Textual](https://textual.textualize.io/)** in Python... In short, **everyone had their own modern TUI framework, except Java**.
The Java language runs the largest financial systems and Android applications but, paradoxically, before TamboUI
there was no framework to make it easier to develop terminal applications.

Well, not quite, since until now Java had:

- **[JLine 3](https://github.com/jline/jline3)** for low-level terminal handling,
- **[picocli](https://github.com/remkop/picocli)** for declarative CLIs,
- and the aging **[Lanterna](https://github.com/mabe02/lanterna)**, for doing Swing in a terminal.

But **nothing equivalent to Ratatui or React Ink**. This gap is precisely what triggered the creation of TamboUI.
The story is amusing: on **[Bluesky](https://bsky.app/profile/melix.champeau.me/post/3m7ulazaogt25)**, Cédric was wondering
which TUI frameworks Claude Code used.
Max replied "*probably Ratatui*". The upshot: they used **Claude Code** to port Ratatui to Java,
then quickly moved away from the initial port to design **a framework built for Java developers**,
multi-layered and compatible with **GraalVM Native Image**. The first public release was announced on **February 17, 2026**
in the joint article by [Cédric](https://melix.github.io/blog/2026/02/17-announcing-tamboui.html)
and [Max](https://xam.dk/blog/announcing-tamboui/).

Along the way, the old excuses are swept aside:

| Usual excuse | The speakers' answer |
|---|---|
| "Java is too slow to start" | No, especially with **GraalVM native images**: instant startup |
| "Complicated to install and run" | No, a single **JBang** command line is enough |
| "Distributing your Java app is a nightmare" | Not anymore with **JReleaser**: multi-format releases, in a single command and from any device |
| "Java is too verbose" | Switch to **modern Java**: records, sealed types, pattern matching, switch expressions |

## First contact in 30 seconds

If **[JBang](https://www.jbang.dev/)** is installed on your machine, launching the **TamboUI demo** suite takes a single command:

```shell
jbang demos@tamboui
```

On the menu: search **filters**, scrollable **tables**, **calendars**, a **canvas**, **emoji** support
and even **image** and **video** rendering in the terminal. All without building the project.

For a *Hello, World*, you can write a single `HelloWorld.java` file and run it with `jbang HelloWorld.java`:

```java
//DEPS dev.tamboui:tamboui-tui:LATEST
//DEPS dev.tamboui:tamboui-jline3-backend:LATEST

import dev.tamboui.tui.TuiRunner;
import dev.tamboui.tui.event.KeyEvent;
import dev.tamboui.widgets.paragraph.Paragraph;
import dev.tamboui.text.Text;

public class HelloWorld {
    public static void main(String[] args) throws Exception {
        try (var tui = TuiRunner.create()) {
            tui.run(
                    (event, runner) -> switch (event) {
                        case KeyEvent k when k.isQuit() -> {
                            runner.quit();
                            yield false;
                        }
                        default -> false;
                    },
                    frame -> frame.renderWidget(
                            Paragraph.builder()
                                    .text(Text.from("Hello, TamboUI! Press 'q' to quit."))
                                    .build(),
                            frame.area())
            );
        }
    }
}
```

A few details to appreciate:

* **try-with-resources** to release the terminal cleanly,
* **switch pattern matching** on events
* and **zero plumbing** to handle the event loop or resizing.

## A three-layer architecture

One of TamboUI's strengths is that it offers **three levels of abstraction**, to be chosen according to your needs:

- **High**: based on the **Toolkit DSL**, declarative, builder API, widgets can be used
- **Mid**: the `TuiRunner` class, which handles the event loop and terminal rendering
- **Low**: a low-level API named **Immediate Mode**, for purists

### 1. Low level: `Backend` + Immediate Mode

The **[`Backend`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-core/src/main/java/dev/tamboui/terminal/Backend.java)**
interface is the lowest layer of the TamboUI architecture: it is the one that talks directly to the terminal.
It takes care of all the low-level operations: cursor positioning, line insertion, scrolling,
escape character handling, resize detection and reading user input.

TamboUI offers **three interchangeable implementations** depending on the execution context:

| Backend | Specialty | Java version |
|---|---|---|
| **`tamboui-jline3-backend`** | The **default** choice, based on the Java Console Library [**JLine 3**](https://github.com/jline/jline3) | 8+ |
| **`tamboui-aesh-backend`** | Remote terminal accessible over **SSH** or the **Web** (via the Another Extendable SHell library, [Aesh](https://github.com/aeshell/aesh)) | 8+ |
| **`tamboui-panama-backend`** | Native access via [**project Panama / FFM**](https://www.roray.dev/blog/java-io-uring-ffm/) | 22+ |

This split into separate backends lets TamboUI run in a classic local terminal
as well as in a remote context (SSH, web), or take advantage of the modern native APIs of the JVM.
TamboUI can be integrated into Java 8 applications just as well as Java 26 ones.

At the heart of the rendering is a model inspired by Ratatui: `Buffer` -> `Cell` -> `Style`.
![TamboUI's Buffer, Cell and Style data model](buffer-cell.png)
On each frame, the widgets completely rewrite a 2D **`Buffer`** of cells in memory,
without keeping any memory of the previous state.
This is the principle of **Immediate Mode**, a paradigm used for example in 1997 in the game Quake 2 running on
OpenGL.
TamboUI then adds **double buffering** on top:
it computes a **diff between the current buffer and the previous frame**
so as to send the terminal only the cells that have actually changed, thereby limiting I/O.
The two mechanisms therefore coexist: Immediate Mode governs how the widgets write to the buffer,
while double buffering governs how that buffer is sent to the terminal.

Next came a run of the **colors-rgb-demo** with jbang:
![colors_rgb demo running at 62 fps in the terminal](colors-rgb.png)
The framerate is 62 fps on my laptop.
Naturally, the larger the terminal window, the lower the framerate.
It is not Java that brings the refresh rate down, but the terminal's I/O.

The [`ColorsRgbDemo`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/demos/colors-rgb-demo/src/main/java/dev/tamboui/demo/ColorsRgbDemo.java)
class shows an example of low-level code that manually initializes a terminal in raw mode (full screen and hidden cursor),
then runs in a loop that redraws the user interface on each frame.

```java
try (Backend backend = BackendFactory.create()) {
        backend.enableRawMode();
    backend.enterAlternateScreen();
    backend.hideCursor();

Terminal<Backend> terminal = new Terminal<>(backend);
    backend.onResize(() -> terminal.draw(this::ui));

        while (running) {
        terminal.draw(this::ui);
int c = backend.read(1); // timeout 1ms
        if (c == 'q' || c == 'Q' || c == 3) running = false;
        }
}
```

### 2. Middle level: `TuiRunner`

Most devs do not want to write the event loop by hand or use low-level APIs.
This is one of TamboUI's strengths. They can choose the level of abstraction and fall back on 2 other approaches:
1. `TuiRunner`: event loop, resize handling, animation ticks
2. `Toolkit`: declarative user interface, focus management

At the intermediate level, the [`TuiRunner`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-tui/src/main/java/dev/tamboui/tui/TuiRunner.java)
takes care of:

- the poll / parse / dispatch event loop,
- **resize handling**,
- **event ticks** for animations (disabled if you don't need them)
- a **single render thread** (like Swing or JavaFX) with a thread-safe `runOnRenderThread()`

Here are 17 lines of code that create an interactive counter: the up/down keys increment or decrement a value
centered on the screen, and the `q` key quits the application.

```java
int[] count = {0}; 
try (var tui = TuiRunner.create()) {
        tui.run( 
		(event, runner) -> switch (event) {
        case KeyEvent k when k.isQuit() -> { runner.quit(); yield false; }
        case KeyEvent k when k.isUp() -> { count[0]++; yield true; }
        case KeyEvent k when k.isDown() -> { count[0]--; yield true; }
default -> false;
        },
frame -> frame.renderWidget(
        Paragraph.builder()
				.text(Text.from("Count: " + count[0]))
        .centered()
				.build(),
			frame.area())
        );
        }
```

The `tickRate()` method of `TuiConfig.Builder` also lets you configure the interval between two ticks
(e.g. `Duration.ofMillis(16)` for about 60 FPS).
The `TuiRunner` relies on the JDK's `ScheduledExecutorService::scheduleAtFixedRate` method
to refresh the terminal at a fixed interval.


### 3. High level: `Toolkit` (declarative DSL)

**`Toolkit`** is the most *modern* Java API, designed to build apps without any plumbing.
It offers a higher level of abstraction than the `TuiRunner`:

* **Declarative user interface** based on components
* **Automatic focus management** (Tab / Shift+Tab)
* **Automatic event routing** to the active element
* **Key handlers** using `@OnAction` annotations, which remind me of Spring MVC handlers.


The abstract class `ToolkitApp` lets you create an application from scratch in a few lines.
Here is the previous counter example reimplemented with `ToolkitApp`:

```java
public class CounterApp extends ToolkitApp {

    private int count = 0;

    @Override
    protected Element render() {
        return column(
                panel(text("Count: " + count).bold().cyan())
                        .title("Counter").rounded().fill(),
                panel(text(" ↑/↓: change  q: quit ").dim())
                        .rounded().length(3)
        );
    }

    @OnAction(Actions.MOVE_UP)
    void inc(Event e) {
        count++;
    }

    @OnAction(Actions.MOVE_DOWN)
    void dec(Event e) {
        count--;
    }

    public static void main(String[] args) throws Exception {
        new CounterApp().run();
    }
}
```

The business logic is identical, but this object-oriented version delegates all the plumbing
(event loop, tick, rendering) to `ToolkitApp`. The declarative code focuses on what it should display
and how to react to events.

In the `render()` method, you can use composition with stateful components.

The Toolkit DSL provides:
- factory methods (`text`, `panel`, `row`, `column`, `spacer`, `gauge`, `list`, `table`, `tabs`, `barChart`, `chart`, `canvas`,
`calendar`, `sparkline`, `textInput`...)
- a **fluent API** for styling: `.bold()`, `.cyan()`, `.onBlue()`, `.rounded()`, `.borderColor()`...


## Widgets

The `tamboui-widgets` module provides a library of basic widgets,
all of which implement one of the 2 interfaces
[`Widget`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-core/src/main/java/dev/tamboui/widget/Widget.java) or
[`StatefulWidget`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-core/src/main/java/dev/tamboui/widget/StatefulWidget.java):

```java

@FunctionalInterface
public interface Widget {

    void render(Rect area, Buffer buffer);
}
```

Here are a few basic widgets:

- [`Block`](https://github.com/tamboui/tamboui/tree/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/block):
  container with borders, title, padding
- [`ListWidget`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/list/ListWidget.java):
  scrollable list with selection
- [`Table`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/table/Table.java):
  rows/columns grid with selection
- [`Monthly`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/calendar/Monthly.java):
  monthly calendar
- [`TextInput`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/input/TextInput.java):
  text input field for a form

A `Widget` is used through the **builder pattern**.
The `HelloWorld` application shown earlier calls the `builder()` of the
[`Paragraph`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-widgets/src/main/java/dev/tamboui/widgets/paragraph/Paragraph.java) widget:

```java
Paragraph.builder()
        .text(Text.from("Hello, TamboUI! Press 'q' to quit."))
        .build()
```

Examples of the calendar, gauge and table widgets:
![Monthly calendar widget, April 2026](widget-calendar.png)
![Gauge widget showing 44%](widget-gauge.png)
![Table widget showing a list of employees with selection and a detail panel](widget-table.png)

See the [Widgets Demos](https://tamboui.dev/docs/main/demos-widgets.html) page for animated demos.

## Layout manager

[Inspired by Ratatui](https://ratatui.rs/concepts/layout/), the layout relies on a system of **constraints** rather than
on flexbox / grid.
Here is a code example showing how to split a screen horizontally into sidebar + content:

```java
Layout layout = Layout.horizontal()
        .constraints(
                Constraint.length(20),  // Sidebar: fixed width of 20 characters
                Constraint.fill())      // Content: takes all the remaining space
        .spacing(1);                // 1 character of spacing between the two
```

The constraints available on the
[`Constraint`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-core/src/main/java/dev/tamboui/layout/Constraint.java) interface:
`length(n)`, `percentage(n)`, `ratio(num, den)`, `min(n)`, `max(n)`, `fill()`.
The [`Solver`](https://github.com/tamboui/tamboui/blob/v0.2.0/tamboui-core/src/main/java/dev/tamboui/layout/cassowary/Solver.java)
computes the sizes while respecting the priorities.

We were then treated to a **drag and drop** demo.

## TachyonFX: the visual sugar

A nice surprise: TamboUI ships with a
[`tamboui-tfx`](https://github.com/tamboui/tamboui/tree/v0.2.0/tamboui-tfx) module
(a Java port of **[tachyonfx](https://github.com/junkdog/tachyonfx)**), compatible with **Java 8**,
which brings **effects and animations** to the terminal.
On the menu: **transition effects** (fade-in / fade-out), **text transitions**,
**spatial patterns** (radial, diagonal, sweep) and **effect composition** (for even more elaborate
animations).

A composed visual effect that chains a color transition followed by a dissolve with quadratic interpolation:

```java
Effect chained = Fx.sequence(
        Fx.fadeFromFg(Color.CYAN, 1500, Interpolation.SineInOut),
        Fx.dissolve(2000, Interpolation.QuadOut)
);
```

Yes, TamboUI lets you add an animated **splash screen** to your DevOps tool. To try it out, a single command line:

```shell
jbang tfx-demo@tamboui/tamboui
```

## GraalVM

TamboUI supports **native compilation with GraalVM**.
The demos run with `jbang` during this talk used the JVM.
But you can ship the code with GraalVM for better performance and a small memory footprint.
TamboUI requires no configuration for reflection.
The commands to build and then run a native terminal application:

```shell
./gradlew nativeCompile
./build/native/nativeCompile/myapp 
```

The binary is about 10 MB and starts in a few ms.

## An emerging ecosystem

Within a few months, several OSS tools have already been built on TamboUI:

- **[maveniverse/pilot](https://github.com/maveniverse/pilot)**: interactive TUI for Maven (Maven Central
  search, `mvn dependency:tree`)
- **[jskills](https://github.com/maxandersen/jskills)**: search for and install agent skills.
- **[jabtop](https://github.com/maxandersen/jabtop)**: AI agent monitor for the terminal (like htop but for your
  Claude Code, Codex CLI... sessions),
- **[JFR Shell](https://github.com/btraceio/jafar/tree/main/jfr-shell)**: lets you explore and analyze Java Flight Recorder (JFR) files

## Conclusion

TamboUI is still **experimental** (version `0.2.0` as of May 2, 2026) and the APIs will most certainly change.
Cédric and Max drew on the best of the Java ecosystem (DSL, annotations, pattern matching)
and the best of the TUI ecosystem (Ratatui, React Ink).
The **architecture** is sound. The **three API levels** make the framework as accessible for a *Hello World* as for a complex app.
The **JBang + GraalVM + JReleaser** combination makes shipping a Java terminal app as simple as in Go or Rust.
Java is catching up, just as it did a few years ago with LangChain4j and Spring AI to embrace GenAI.

Personally, I don't know yet whether I will get the chance to code a terminal tool any time soon,
but I'm delighted to see that Java finally has a modern framework for it.
I will be able to keep using Picocli for my CLIs, since the `tamboui-picocli` module provides seamless integration:
you extend `TuiCommand`, then add your `@Option` / `@Command` as usual.

> Make 2026 the year of Java in the terminal

At the end of their talk, Max and Cédric asked us to blog about TamboUI. Mission accomplished on my side.

## References

- [Official website - tamboui.dev](https://tamboui.dev/)
- [GitHub repository - tamboui/tamboui](https://github.com/tamboui/tamboui)
- [Cédric Champeau's announcement (02/17/2026)](https://melix.github.io/blog/2026/02/17-announcing-tamboui.html)
- [Max Andersen's announcement](https://xam.dk/blog/announcing-tamboui/)
- [TamboUI technical documentation](https://tamboui.dev/docs/main/)
- [Trailer announcing the TamboUI release](https://youtu.be/ERAp2vRHX3M)
- [Slides of the talk given at Devoxx France 2026](https://tamboui.github.io/devoxx-france-2026/)
- [Ratatui - the Rust inspiration](https://ratatui.rs/)
- [JBang](https://www.jbang.dev/) - [JReleaser](https://jreleaser.org/) - [Picocli](https://picocli.info/)

TamboUI release trailer:
{{< youtube ERAp2vRHX3M >}}
