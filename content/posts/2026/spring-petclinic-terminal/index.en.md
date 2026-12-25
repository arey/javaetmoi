---
title: "Spring Petclinic in your terminal"
date: "2026-08-23T10:21:00+02:00"
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/08/spring-petclinic-terminal/
author: Antoine Rey
categories:
  - spring
  - experience-report
tags:
  - java
  - tamboui
  - graalvm
  - spring-boot
  - tui
  - spring-petclinic
usePageBundles: true
featureImage: screenshot-welcome-screen-v2.png
featureImageAlt: "Spring Petclinic Terminal welcome screen"
thumbnail: logo-tamboui.jpg
toc: true
summary: |-
  In [a previous article published in May](/2026/05/tamboui-java-in-the-terminal/) (in French),
  I looked back at how I discovered **[TamboUI](https://tamboui.dev/)** at the Devoxx France 2026 conference:
  a modern Java framework for building terminal user interfaces (known as **TUIs**).

  To sharpen my skills, but mostly for fun, I set about **porting Spring Petclinic
  from the web to the terminal**. This migration gave birth to a new fork:
  **[spring-petclinic-terminal](https://github.com/spring-petclinic/spring-petclinic-terminal)**.

  ![Spring Petclinic Terminal welcome screen](/2026/08/spring-petclinic-terminal/screenshot-welcome-screen.png)
---

In [a previous article published in May](/2026/05/tamboui-java-in-the-terminal/) (in French),
I looked back at how I discovered **[TamboUI](https://tamboui.dev/)** at the Devoxx France 2026 conference:
a modern Java framework for building terminal user interfaces (known as **TUIs**).
I covered its origins, its 3-layer architecture, some of its widgets and
a few small standalone demos running with **[JBang](https://www.jbang.dev/)**.

![TamboUI logo:left](logo-tamboui.jpg)
A question then crossed my mind: **how does TamboUI integrate into enterprise applications,
which are themselves usually built on frameworks such as Spring Boot or Quarkus?**
Regular readers of my blog know that I like to answer this kind of question by getting my hands dirty with code.
As a member of the [Spring Petclinic community](https://github.com/spring-petclinic), I use this reference application
of the Spring ecosystem to explore and experiment with new technological approaches,
as I did recently with [Spring Modulith](/en/2026/04/discovering-spring-modulith/)
and [jOOQ](/en/2025/06/from-spring-data-jpa-to-jooq/).

![Spring Boot logo:right](logo-spring-boot.png)
To sharpen my skills, but mostly for fun, I set about **porting Spring Petclinic from the web to the terminal**.
My goal was clear: keep the backend intact if possible and entirely replace the web layer
with a keyboard-driven TUI, while trying to make the most of TamboUI's capabilities.
This migration gave birth to a new fork: **[spring-petclinic-terminal](https://github.com/spring-petclinic/spring-petclinic-terminal)**.

{{< youtube 6Kinia2X2JU >}}

Rather than a step-by-step migration guide, I chose to offer you a **guided tour
of TamboUI's features as seen through Spring Petclinic**.

## Migration strategy

With its many variants, Spring Petclinic can be seen as the playground of the Spring ecosystem.
There are already [more than twenty forks](https://spring-petclinic.github.io/docs/forks.html): REST, Kotlin, GraphQL,
Spring Framework (without Spring Boot), Microservices with Spring Cloud, Angular, React, Flutter, Vaadin, Spring Data JDBC...
Each fork illustrates the use of a different technology on **a well-known business domain**:
owners (`Owner`), their pets (`Pet`) and visits (`Visit`) carried out by
veterinarians (`Vet`).

That is precisely what makes it an excellent candidate for testing TamboUI: since the business model
and its rules are known, we can **focus on the presentation layer** and evaluate the framework
on the only ground that matters here: the UI in the terminal.

The [canonical version of Spring Petclinic](https://github.com/spring-projects/spring-petclinic) is a fairly
classic web application, built with **Spring Boot**, **Spring MVC**, **Thymeleaf** and **Bootstrap**.
Here is a screenshot of its **Owners screen**:
![Owners screen of the canonical version of Spring Petclinic](screenshot-spring-petclinic-original.png)

The strategy of the **[spring-petclinic-terminal](https://github.com/spring-petclinic/spring-petclinic-terminal)** fork is twofold:

1. **Keep the whole backend intact if possible**: JPA entities, Spring Data repositories, H2/MySQL/PostgreSQL
   schemas, Caffeine cache. The service and persistence layers do not change, or only slightly.
2. **Entirely replace the web layer** (Spring MVC + Thymeleaf + Bootstrap) with TUI screens
   built with TamboUI.

The difference is captured by commit [`2152497`](https://github.com/spring-petclinic/spring-petclinic-terminal/commit/2152497d544dac8c30a5ee26127002698173f8e8), whose stats are:

```
129 files changed, 6433 insertions(+), 22945 deletions(-)
```

Make no mistake: 80% of the deletions come from the generated `petclinic.css` and from 2 fonts of the web interface
that were not reused.

## Architecture of Spring Petclinic Terminal

TamboUI is still young. Its ecosystem is even younger.
To my knowledge, there is no official Spring Boot starter yet.
During my research, I did come across the [tamboui-spring](https://github.com/KyleKreuter/tamboui-spring) OSS project.
But since it had neither references nor releases, I preferred not to use it and went for a hand-made integration instead,
without any intermediate glue code beyond my control.

In Spring Petclinic Terminal, all the code of the presentation layer (TUI) is centralized in the
**Java package `org.springframework.samples.petclinic.terminal`**.

First surprise when you launch the app: **no port is opened**, no Tomcat or Jetty is needed.
Just like a batch application, a TUI application starts with a simple main and does not require a web server.
In the `application.properties` configuration file, we therefore force the application type to `NONE`:

```properties
# Terminal application — no embedded web server
spring.main.web-application-type=none
```

The main class [`PetClinicApplication`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/PetClinicApplication.java) remains unchanged.
All the TamboUI code is integrated into the existing application as Spring beans.
The entry point of the TUI presentation layer lives in the [`PetClinicTuiRunner`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/PetClinicTuiRunner.java) bean, which implements the
`ApplicationRunner` interface and delegates the startup of the TUI loop to the main class [`PetClinicTui`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/core/PetClinicTui.java),
responsible for orchestrating the screens and the navigation between them:
```java

@Component
public class PetClinicTuiRunner implements ApplicationRunner {

    private final PetClinicTui tui;

    public PetClinicTuiRunner(PetClinicTui tui) {
        this.tui = tui;
    }

    @Override
    public void run(@NonNull ApplicationArguments args) {
        tui.run();
    }
}
```

The table below summarizes the main architectural changes between the web version
and the terminal version of Spring Petclinic:

| Aspect             | Before (web)                      | After (terminal)                                    |
|--------------------|-----------------------------------|-----------------------------------------------------|
| Application type   | `WebApplicationType.SERVLET`      | `WebApplicationType.NONE`                           |
| Network port       | 8080                              | **none**                                            |
| Entry point        | `@SpringBootApplication` + Tomcat | `@SpringBootApplication` + **`PetClinicTuiRunner`** |
| UI rendering       | Thymeleaf (HTML) + Bootstrap      | TamboUI Toolkit DSL (TUI)                           |
| Presentation layer | **6** Spring MVC `@Controller`    | 10 typed `@Component` screens                       |
| Application logic  | Mixed into the controllers        | 4 dedicated `@Service`                              |
| Data layer         | JPA / Hibernate                   | **unchanged**                                       |

## Modeling a TUI screen

In [my previous article](/2026/05/tamboui-java-in-the-terminal/) (in French), I described the **three API levels** offered by TamboUI:
1. Low-level `Backend`
2. Intermediate `TuiRunner`
3. Declarative `Toolkit`

Petclinic relies on TamboUI's **highest** level: the **Toolkit DSL**.
For the setup, a few intermediate-level API calls are needed to configure the backend, error handling and the CSS engine.

The integration is based on the three principles detailed below.

### One Spring bean per screen

All screens implement the same [`PetClinicScreen`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/core/PetClinicScreen.java) interface and **declare themselves responsible** for one
screen, identified by the [`ScreenId`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/core/ScreenId.java) enum. This interface makes it possible to implement the **service locator** pattern:

```java
public interface PetClinicScreen {
    
    ScreenId screenId();    // Name of the screen (ScreenId enum) managed by the bean

    default void onEnter() { // Callback invoked each time the screen is entered 
    }
    
    Element render();  // Tree of TamboUI components to display

    // ...
}
```

The Spring Framework injects a `List` of `PetClinicScreen` into the constructor of `PetClinicTui`,
which creates the typed routing table `Map<ScreenId, PetClinicScreen>`:

```java

@Component
public class PetClinicTui {

    private final AppState state;

    private final Map<ScreenId, PetClinicScreen> screens;

    public PetClinicTui(AppState state, List<PetClinicScreen> screens) {
      this.state = state;
      this.screens = screens.stream().collect(Collectors.toMap(PetClinicScreen::screenId, Function.identity()));
    }
}
```

Adding a new screen therefore boils down to creating a `@Component` class that implements `PetClinicScreen`.
At application startup, Spring scans this bean and injects it into the list, without us having to modify the main class.

### A shared global state and one state per screen

Unlike a web application, which can be accessed by several users, a TUI application
is single-user. It can therefore keep a **global state** in a singleton bean.
While the application is in use, only one screen is active.
This is precisely the role of the [`AppState`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/core/AppState.java) class: it holds the global context of the application
(current screen, selected owner/pet, read/edit mode).
Navigation happens through **state mutation**:

```java
public void navigateTo(ScreenId nextScreen) {
  this.currentScreen = nextScreen; // the next frame will resolve and render this new screen
}
```

In addition to this global state shared by all screens, each screen has its own local state bean
(e.g. [`OwnerSearchState`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/owners/OwnerSearchState.java) for the [`OwnerSearchScreen`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/owners/OwnerSearchScreen.java) screen).

### Declarative rendering

The `Toolkit` DSL provides factory methods (`panel`, `column`, `row`, `text`,
`textInput`, `spacer`...) as well as a fluent API for styling (`.bold()`, `.rounded()`, `.fill()`...).
Each screen implements the `render()` method, which returns a tree of `Element` representing the user interface.
Excerpt from the `OwnerSearchScreen` class:
```java
@Override
public Element render() {
  Element body = column(spacer(1),
          panel(column(spacer(1), text("  " + messages.get("tui.owner.searchPrompt")).bold(), spacer(1),
                  textInput(searchState.searchInput()).rounded()
                          .focusedBorderColor(FormFields.FOCUSED_BORDER)
                          .id("owner-search-input")
                          .onSubmit(this::executeSearch)
                          .onKeyEvent(this::handleKey),
                  spacer(1), text("  " + messages.get("tui.owner.searchHint")).addClass("hint"), spacer(1)))
                  .title(messages.get("findOwners"))
                  .titleCenter()
                  .rounded()
                  .fill(),
          spacer(1))
          .fill();

  return chrome(messages.get("tui.appTitle"), body,
          "  Enter: Search   Ctrl+N: " + messages.get("addOwner") + "   Esc: Back   q: Quit  ");
}
```
The `chrome()` utility method acts as a template for rendering the screen:
1. Header with the application title
2. Body of the screen (here, the search form)
3. Shortcut bar in the footer

## Tour of TamboUI's features

Now that we have laid the foundations of the architecture, let me take you on a **tour of the TamboUI features**
used in Petclinic.

### Constraint-based layout

Glimpsed in the previous section, TamboUI's layout system is based on a **constraint system** inherited from
[Ratatui](https://ratatui.rs/). You compose `column`s and `row`s, and each child declares how it occupies
the space:
- `.length(n)` for a fixed size
- `.fill()` to take up the remaining space
- `.min(n)` for a minimum size
- `.percent(n)` for a percentage of the available space

As an example, here is how the welcome screen divides the space into a menu that takes up the remaining space and an image panel with
a fixed width. Note that an element holds only one constraint: the last call wins. In `menuPanel`, `.fill()` therefore replaces `.min(25)`:

```java
	Element menuPanel = panel(column(spacer(1), text("  " + messages.get("tui.welcome.message")).bold(), spacer(1),
        list(messages.get("tui.menu.owners"), messages.get("tui.menu.vets")).selected(currentSel)
                .id("main-menu")
                .focusable()
                .onKeyEvent(e -> handleKey(e, size, currentSel)),
        spacer(1), text("  " + messages.get("tui.hint.pressQuit")).addClass("hint"), spacer(1)))
        .title(messages.get("tui.mainMenu"))
        .titleCenter()
        .rounded()
        .min(25)
        .fill();

Panel imagePanel = panel(
        column(spacer(),
                row(spacer(), widget(petsImage).length(petsImageDisplayWidth), spacer())
                        .length(petsImageDisplayHeight),
                spacer())
                .fill())
        .title("🐾 " + messages.get("pets"))
        .titleCenter()
        .rounded()
        .length(40);

Element body = column(spacer(1), row(menuPanel, spacer(1), imagePanel).fill(), spacer(1)).fill();
```

No pixel computations, no media queries: you describe the intent and the **constraint
solver** figures it out, even when the window is resized.
![Constraints on the welcome screen](welcome-screen-layout-annotated.png)

### Images in the terminal

![Pets:left](pets.png)
The `tamboui-image` module renders images through the terminal's graphics protocols or, failing that,
through [Unicode block elements](https://en.wikipedia.org/wiki/Block_Elements).
When the terminal allows it (e.g. in iTerm2), the welcome screen displays the beautiful `pets.png` image,
the symbol of Spring Petclinic. We are no longer in the ASCII terminal of the 80s.
Displaying images is a feature also found in CLI coding agents, which generate
and then display screenshots and diagrams.

The [`PetsImageLoader`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/welcome/PetsImageLoader.java) class relies on TamboUI's `Image` widget to load the image.
One subtlety: when `spring-petclinic-terminal` is compiled in GraalVM native mode,
loading the PNG file fails because it depends on the `java.awt.image.BufferedImage` class, which is apparently not supported.
Petclinic then falls back to loading an image in raw ARGB format.

Here is an excerpt of the PNG loading code:

```java
try (InputStream is = PetsImageLoader.class.getResourceAsStream("/images/pets.png")) {
    if (is == null) {
      throw new IllegalStateException("PNG resource not found");
    }
    BufferedImage bufferedImage = ImageIO.read(is);
    return Image.of(ImageData.fromBufferedImage(bufferedImage));
} catch (IOException e) {
    throw new IllegalStateException("Failed to load pets image from /images/pets.png", e);
}
```
The `Image` instance stored in the `petsImage` variable is used when
building the `imagePanel` presented in the previous section.

### Scrollable selection lists

![Language Selection:right](language-selection.png)
The Petclinic application is internationalized and translated into 8 languages. English is the default language.
Users can change the language at any time with the `Ctrl+L` shortcut.
A selection list then appears, with the current language highlighted.
The selection is made with the keyboard (up/down arrows + Enter).

The [`LanguageSelectScreen`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/i18n/LanguageSelectScreen.java) class implements the language selection screen.
It relies on TamboUI's **`list` widget**. The latter is configured
so that the selection is highlighted and the scrollbar only appears
when the number of items (languages) exceeds the height of the screen.

```java
List<String> items = Arrays.stream(LOCALES).map(SupportedLocale::displayLabel).toList();
ListElement<?> menu = list(items)
        .selected(selectedIndex)
        .title(messages.get("tui.language.title"))
        .rounded()
        .fill()
        .id("language-list")
        .focusable()
        .highlightSymbol("▶ ")
        .autoScroll()
        .scrollbar(ScrollBarPolicy.AS_NEEDED);
```

### Paginated tables

You can search for an owner by last name.
The result is displayed in a **table** rendered by the **`table` widget**.
![Table listing the owner search results](owners-table.png)

The [`OwnerListScreen`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/owners/OwnerListScreen.java) class implements the owner list screen.
Here is an excerpt from its rendering method:
```java
List<Owner> owners = searchState.ownerSearchResults();
TableState tableState = ownerListState.tableState();

List<Row> rows = owners.stream()
        .map(o -> Row.from(o.getFirstName() + " " + o.getLastName(), o.getCity(), o.getTelephone(),
                messages.format("tui.format.petsCount", o.getPets().size())))
        .toList();

List<Row> displayRows = rows.isEmpty() ? List.of(Row.from(messages.get("tui.no.owners"))) : rows;

TableElement ownerTable = table()
    .header(messages.get("name"), messages.get("city"), messages.get("telephone"), messages.get("pets"))
    .widths(Constraint.fill(), Constraint.length(16), Constraint.length(12), Constraint.length(10))
    .rows(displayRows)
    .state(tableState)
    .highlightSymbol("▶ ")
    .title(" " + messages.get("owners") + "  --  Page " + ownerListState.currentPage() + " / "
            + ownerListState.totalPages() + " ")
    .rounded()
    .fill()
    .id("owner-list")
    .focusable();
```

Pagination is still handled by Spring Data JPA.
The `executeSearch()` method of the `OwnerSearchScreen` class goes through `OwnerService`, which queries the [`OwnerRepository`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java) repository
to retrieve a `Page<Owner>` instance and store it in the `OwnerSearchState` state.
As for the `previousPage()` and `nextPage()` methods of the `OwnerListScreen` class,
they let you navigate between the result pages.

### Forms and validation

In the web version of Petclinic, form validation relies on Spring MVC's `@Valid` / `BindingResult` duo.

TamboUI does not let you reuse Bean Validation. However, since version 0.1, it has offered
a **native validation system** based on the `Validator` and `FormFieldElement` classes.
TamboUI **runs the validators on every keystroke**.
When a value is invalid, as shown in the pet edit form below,
TamboUI displays the **error message** under the invalid field and **highlights it**.
![Pet edit form](pet-form.png)

Form validation has been implemented on 3 screens.
The [`FormFields`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/shared/FormFields.java) class centralizes the utility methods used to build the form fields
and to get consistent validation across all screens.
The `validated()` method below instantiates a form field with consistent validation and styling:

```java
public static FormFieldElement validated(String label, FormState form, String name, 
        Validator[] validators, Runnable onSubmit, KeyEventHandler onKey) {
  return formField(label, form.textField(name)).formState(form, name)
          .validate(validators)
          .showInlineErrors(true)               // error displayed under the field
          .rounded()
          .focusedBorderColor(Color.GREEN)      // PetClinic green when focused
          .errorBorderColor(Color.RED)          // red when invalid
          .onSubmit(onSubmit)
          .onKeyEvent(onKey);
}
```

Validators are composable. You can thus combine built-in `Validators` (required field, max
length, regex) with home-made validators.
The `Validators` class centralizes the validators provided by TamboUI.
When the built-in validators are not enough, you can create your own.
Example of a reusable ISO date validator:

```java
public static Validator date(String message) {
    return value -> {
        if (value == null || value.isBlank())
            return ValidationResult.valid();
        try {
            LocalDate.parse(value.trim());
            return ValidationResult.valid();
        } catch (DateTimeParseException ex) {
            return ValidationResult.invalid(message);
        }
    };
}
```
Example combining the `required` and `date` validators for the `birthDate` field of the pet edit form:
```java
public Validator[] validatorsFor(String field) {
  return switch (field) {
    // ...
    case BIRTH_DATE -> new Validator[] { Validators.required(messages.get("error.birthDate.format")),
            FormFields.date(messages.get("error.birthDate.format")) };
    default -> throw new IllegalArgumentException("Unknown pet form field: " + field);
  };
}
```

### Drop-down list

![Pet type select:right](pet-type-select.png)
The user selects the pet type (dog, cat, lizard...) through a horizontal drop-down list
(`FieldType.SELECT`) whose state is stored in a `SelectFieldState` instance.

At initialization, the index is selected with the `selectIndex()` method.
When saving, the `selectedIndex()` method retrieves the index of the pet type selected by the user.

```java
List<String> typeNames = this.petTypes.isEmpty() ? List.of(messages.get("tui.loading"))
: this.petTypes.stream().map(PetType::getName).toList();
this.petTypeSelect = new SelectFieldState(typeNames, 0);
```

### A date picker

Whether you are entering a birth date or a visit date, Spring Petclinic lets you enter
the date with the keyboard or through a **real calendar**, accessible with the `F2` key and offering
day / week / month navigation.
![Calendar widget](calendar-widget.png)

The [`DatePickerScreen`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/datepicker/DatePickerScreen.java) calendar dialog relies on the highly configurable **`calendar` widget**:

```java
CalendarEventStore store = CalendarEventStore.empty().add(selected, Style.EMPTY.bold().reversed());
if (!today.equals(selected)) {
    store = store.add(today, Style.EMPTY.underlined());
}
        
Element calendarEl = calendar(selected).dateStyler(store)
  .showMonthHeader()
  .showWeekdaysHeader(Style.EMPTY.fg(Color.CYAN))
  .showSurrounding(Style.EMPTY.dim())
  .firstDayOfWeek(DayOfWeek.MONDAY)
  .title(datePickerState.title())
  .rounded()
  .focusable()
  .id("date-picker-calendar")
  .onKeyEvent(this::handleKey);
```

The selected day and the current day are highlighted simultaneously thanks to a `CalendarEventStore`.
The chosen date is sent back to the calling form through the [`DatePickerState`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/main/java/org/springframework/samples/petclinic/terminal/datepicker/DatePickerState.java) state.

### CSS styling

TamboUI lets you **separate style from code** thanks to `.tcss` stylesheets, whose proprietary syntax
is close to CSS.
Petclinic loads the `petclinic.tcss` theme, excerpted here:

```css
$accent:       #6db33f;
$danger:       red;

Panel {
  border-type: rounded;
}

#app-title {
  color: $accent;
  text-style: bold;
}

.hint {
  text-style: dim;
}
```

As in HTML, components reference **ids** (e.g. `.id("app-title")`) and **classes**
(e.g. `.addClass("hint")`).

Configured in the `run()` method of the `PetClinicTui` class, before the rendering loop starts, the `StyleEngine` applies the theme at render time.
The theme could therefore be changed at the user's request if needed, for example to support a dark or light mode.

```java
public void run() {
    try {
        StyleEngine engine = StyleEngine.create();
        engine.loadStylesheet("petclinic", "/themes/petclinic.tcss");
        engine.setActiveStylesheet("petclinic");
        // ...
        try (ToolkitRunner runner = ToolkitRunner.builder().config(config).styleEngine(engine).build()) {
          // ...
        }
    }
    catch (Exception ex) {
        throw new RuntimeException("TUI runner failed", ex);
    }
}
```

### Testing a TUI

To test a Terminal UI end to end, TamboUI provides a *headless* driver
that simulates keystrokes and inspects the state of the components: **Pilot**.

Some of the Spring tests using MockMvc could thus be reproduced in the terminal with Pilot.
This is the case of [`OwnerSearchScreenTest`](https://github.com/spring-petclinic/spring-petclinic-terminal/blob/v0.4.0/src/test/java/org/springframework/samples/petclinic/terminal/owners/OwnerSearchScreenTest.java), which replays a **complete user journey**: search => list => owner details
=> adding a visit. All of this in a classic `@SpringBootTest`, with
the `petclinic.tui.enabled=false` property so that the real TUI loop does not start (the Pilot test has its own dedicated loop).

Excerpt from the `when_searching_by_partial_name_da_should_display_both_davis_owners()` method:
```java
try (ToolkitTestRunner test = startTest()) {
    Pilot pilot = test.pilot();

  // The user types "Da", which matches Betty Davis and Harold Davis
  typeText(pilot, "Da");
  pilot.press(KeyCode.ENTER);   // then Enter
  pilot.pause();
  then(appState.currentScreen()).isEqualTo(ScreenId.OWNER_LIST);
  then(searchState.ownerSearchResults())
        .hasSize(2)
        .allMatch(o -> o.getLastName().startsWith("Da"));
  
  // Selects the first result (Betty Davis) with Enter
  pilot.press(KeyCode.ENTER);
  pilot.pause();
  then(appState.currentScreen()).isEqualTo(ScreenId.OWNER_DETAILS);
  // Verifies the application state by directly checking the content of the `OwnerDetailsState` class
  then(ownerDetailsState.cachedOwner()).isNotNull();
  then(ownerDetailsState.cachedOwner().getLastName()).isEqualTo("Davis");
}  
```

The keyboard events triggered by a call to `Pilot.press()` are dispatched
to an event queue processed asynchronously by another thread.
To work around flaky runs of the Pilot test in a GitHub Actions workflow,
I replaced the calls to the `pilot.pause()` method with the custom `awaitScreen()` and `awaitCondition()` methods,
which favor regular polling over a 50ms sleep.

## Playing with the application

If you want to try out the application, nothing could be simpler.
Start by cloning the repo:
```bash
git clone https://github.com/spring-petclinic/spring-petclinic-terminal.git
cd spring-petclinic-terminal
```

Then use either Maven or Gradle to run it:
```bash
# Maven
./mvnw spring-boot:run

# or Gradle
./gradlew bootRun
```

Just like the original version, the `spring-petclinic-terminal` application supports native compilation with GraalVM.
Here is how to build the native binary and then run it without a JVM:
```bash
./mvnw -Pnative native:compile
target/spring-petclinic-terminal
```
As a prerequisite, native compilation requires [GraalVM](https://www.graalvm.org/) to be installed.

## Conclusion

This port of Spring Petclinic from Spring MVC to a TUI shows that TamboUI
offers the features needed to develop business applications. Petclinic will
probably be the only business application ever developed with TamboUI, because in practice
there is little point in doing so.
Fun, and assisted by GitHub Copilot, this exercise took me back to the 80s,
the pre-Windows era when all business applications were developed in text mode.

Now complete, this port answers the initial question: **yes, TamboUI holds its own on a
real application.** Beyond the demos, the framework offers everything a serious data entry
application expects:
- **forms with validation** and visual feedback for each field,
- **rich widgets** (lists, tables, calendar, images, select fields, text input),
- smooth and intuitive **keyboard navigation**,
- **styling separated from the code** via TCSS,
- **testing tools** (Pilot) that replay real user journeys,
- and integration with other frameworks such as Spring.

The integration with Spring Boot was effortless, without any particular problem.
TamboUI is still young (version `0.4.0`) and its APIs are still evolving, but the Petclinic port
already reveals a surprisingly complete framework that is pleasant to use.
The "tambouille" (French slang for home cooking) has turned out just right.


## References

* 📦 **Source code**: [github.com/spring-petclinic/spring-petclinic-terminal](https://github.com/spring-petclinic/spring-petclinic-terminal)
* 🔗 **Previous article**: [TamboUI : Java dans le terminal](https://javaetmoi.com/2026/05/tamboui-java-in-the-terminal/) (in French)
* 📚 **TamboUI documentation**: [tamboui.dev](https://tamboui.dev/)
