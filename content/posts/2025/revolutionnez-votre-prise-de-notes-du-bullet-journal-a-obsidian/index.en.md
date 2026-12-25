---
author: Antoine Rey
categories:
  - conference
date: "2025-10-30T16:45:25+00:00"
thumbnail: Obsidian_logo.png
usePageBundles: true
toc: true
summary: |-
  At the [Devfest Nantes 2025](https://devfest2025.gdgnantes.com/) conference, I attended a talk by **[Hoani Cross](https://linktr.ee/hoani.cross)**
  about **note-taking**. Though far from new, this topic really struck a chord with me.
  As it happens, some of the **articles published on this blog** (including the one you are reading) come from notes written
  at conferences, during personal projects or while keeping up with technology.

  In the talk, Hoani introduces **[Obsidian](https://obsidian.md/)** and explains **how he uses it every day** to **take notes**
  and **manage his activities**, both professional and personal.<br>I came out of the presentation somewhat unsettled.
  Hoani uses Obsidian as a digital **Bullet Journal** (also known as a "**bujo**") to compile **notes**, **memos**, **goals**, **reminders**,
  **tracking**, **schedules** and **favorites**. His use of it is really advanced and very regular.
  I couldn't see myself spending as much time on Obsidian as he does.

  The other area where Obsidian seems to excel is the ability to build yourself a **Second Brain**.
  Notes can be linked together using **Maps of Content** (MOC). An alternative to **hashtags** and to hierarchical organization
  into **folders** and subfolders.<br>A Map of Content note is akin to a theme, a main topic, to which notes are linked bidirectionally,
  and which serves as a table of contents and a dashboard. Creating specialized sub-MOCs is also possible.
  This comes close to the web, hyperlinks and **mind mapping**.<br>In this post, I'd like to report on Hoani's talk
  and let you discover how he uses Obsidian.

  ![Photo of Hoani Cross's talk at DevFest Nantes 2025](/2025/10/revolutionnez-votre-prise-de-notes-du-bullet-journal-a-obsidian/DevFest-Nantes-2025-Obsidian.jpg)
tags:
  - devfest
  - obsidian
title: 'Revolutionize your note-taking: from Bullet Journal to Obsidian'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/10/revolutionize-your-note-taking-from-bullet-journal-to-obsidian/

---
At the [Devfest Nantes 2025](https://devfest2025.gdgnantes.com/) conference, I attended a talk by **[Hoani Cross](https://linktr.ee/hoani.cross)**
about **note-taking**. Though far from new, this topic really struck a chord with me.
As it happens, some of the **articles published on this blog** (including the one you are reading) come from notes written
at conferences, during personal projects or while keeping up with technology.

In the talk, Hoani introduces **[Obsidian](https://obsidian.md/)** and explains **how he uses it every day** to **take notes**
and **manage his activities**, both professional and personal.  
I came out of the presentation somewhat unsettled.
Hoani uses Obsidian as a digital **Bullet Journal** (also known as a "**bujo**") to compile **notes**, **memos**, **goals**, **reminders**,
**tracking**, **schedules** and **favorites**. His use of it is really advanced and very regular.
I couldn't see myself spending as much time on Obsidian as he does.

The other area where Obsidian seems to excel is the ability to build yourself a **Second Brain**.
Notes can be linked together using **Maps of Content** (MOC). An alternative to **hashtags** and to hierarchical organization
into **folders** and subfolders.  
A Map of Content note is akin to a theme, a main topic, to which notes are linked bidirectionally,
and which serves as a table of contents and a dashboard. Creating specialized sub-MOCs is also possible.
This comes close to the web, hyperlinks and **mind mapping**.  
In this post, I'd like to report on Hoani's talk and let you discover how he uses Obsidian.

![Hoani presenting Obsidian at DevFest Nantes 2025](DevFest-Nantes-2025-Obsidian.jpg)

## From paper to Obsidian

Hoani Cross, a senior backend architect at Sfeir, tells us about having used many handwritten notebooks to learn and to structure his thinking.
Hoani practices Bullet Journaling, and the talk is meant to share the results of years of practice.  
Hoani starts by reminding us of the **benefits** of taking notes:

- **Slowing down** to take things in, putting your phone down to focus
- **Etching** things into memory
- Turning listening into **knowledge**, **summarizing** in your own words
- **Training** **your brain**: mental exercise, rephrasing, concentration
- **Connecting** **ideas** that are sometimes far apart
- **Improving your understanding** while building a personal library (the famous Second Brain)

A **Bullet Journal** (Bujo) enthusiast, Hoani long used a notebook with numbered pages, a pen and an index at the front.
The notebook had one page per day containing ideas, notes, variable tracking (energy / mood) and special topics.
To find his way around, he uses notation conventions called the [Bullet Journal Key](https://macoherence.com/les-clefs-du-bullet-journal/).
For example: a square for a task.  
First limitation: you cannot do a text search in a Bujo.

Hoani tried switching to digital notebooks with the [reMarkable](https://remarkable.com/) and tested various applications:
OneNote, EverNote, Notion, Keep, Joplin. None of them measured up to Obsidian, which is almost perfect for the following reasons:

- Based on the lightweight markup language **Markdown**, which lets authors keep ownership of their data
- Rendering based on the **Electron framework** (like VS Code)
- **Free** software, created during the Covid-19 lockdown, but not open source
- More than **2,500 open source plugins**
- **Cross-platform**: Windows, Linux, MacOS, Android, iOS

Obsidian includes the following **features**:

- **Vault with file explorer**: all notes are stored locally in a folder (called a "vault"), which can be browsed through a built-in explorer.
- **Smart Markdown editor**: a smooth editor combining plain text and instant formatting,
  with support for internal links, code blocks, formulas and tables.
- **Canvas for composing your notes**: a free-form visual space for organizing your ideas as connected cards,
  ideal for brainstorming and concept modeling.
- **_Daily notes_ management**: a daily journal feature for quickly recording thoughts, tasks or reflections, with automatic generation of dated notes.
- **Slides**: instantly turns a note into an interactive presentation, handy for presenting a project or sharing your ideas without leaving Obsidian.
- **Audio recording**: built-in voice capture for recording ideas, meetings or comments, stored and linked directly in the vault.
- **Graph view of the note tree**: a visual representation of the network of links between notes,
  offering a clear and dynamic map of your knowledge ecosystem.

One of Obsidian's strengths is that it is cross-platform: you can start a note by voice on your smartphone,
then pick it up later with a keyboard on your laptop.
There are several [techniques for syncing vaults](https://help.obsidian.md/sync-notes) between devices:

1. Paid built-in service: **Sync** ($4 per month)
1. Cloud storage with **iCloud**, **OneDrive**, **Google Drive**
1. **[Syncthing](https://syncthing.net/)** (OSS): peer-to-peer file synchronization. Your data is never stored in the cloud
1. **Git** plugin (unstable on mobile): personally, this last one is what I use, with a private GitHub repo.

Note that using a Git repo makes it possible to share an Obsidian vault within a team.

## Using Obsidian

Hoani's vault contains all his data, both personal and professional. This can raise a confidentiality issue:
taking work data out to your personal computer may go against your company's security rules.

The vault is organized into 8 main folders:

- Personal notes
- Work notes
- Reading notes (books or YouTube videos)
- Unsorted notes (temporary)
- Second Brain: personal wiki
- Bullet Journal (Bujo)
- Archives
- Templates

Each .md note is structured as follows:

- A **[front matter](https://docs.github.com/en/contributing/writing-for-github-docs/using-yaml-frontmatter)** header for adding metadata
- Body in Markdown
- Hierarchical tags

The following table shows the [Markdown syntax supported by Obsidian](https://help.obsidian.md/obsidian-flavored-markdown):

| Syntax          | Description           |
|-----------------|-----------------------|
| `[[Link]]`      | Internal links        |
| `![[Link]]`     | Embedded files        |
| `![[Link#^id]]` | Block references      |
| `^id`           | Block definition      |
| `[^id]`         | Footnotes             |
| `%%Text%%`      | Comments              |
| `~~Text~~`      | Strikethrough         |
| `==Text==`      | Highlight             |
| `` ``` ``       | Code block            |
| `- [ ]`         | Incomplete task       |
| `- [x]`         | Completed task        |
| `> [!note]`     | Callout (note, info...) |
| (see link)      | Tables                |

In the **Bujo** folder, Hoani relies on the [Periodic Notes](https://github.com/liamcain/obsidian-periodic-notes) plugin to manage periodic notes
and organizes them by year / quarter / month / day.

The [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) plugin lets you manage **tasks** in Obsidian.
The Markdown syntax \[x\] and \[ \] distinguishes a completed task from one still to be done. Emojis can be used for metadata.  
Note that you can create **dynamic tables** using queries, for example to build a **TODO list** for today.

Hoani's **daily** note revolves around a simple bullet list filled in throughout the day.  
Each topic starts with a tag (e.g. #perso, #tech). Hoani uses sub-lists to go into the details of the topic.  
Every day, Hoani opens that day's Daily note and

- Looks at the tasks to be done
- Takes notes as a bullet list
- Creates a task when necessary
- Closes the completed tasks

## The benefits of going digital

Compared with handwriting, going digital has many benefits:

- Personalizing the daily note by adding whatever comes to mind
- Tracking daily variables (such as time spent practicing [Kendama](https://en.wikipedia.org/wiki/Kendama))
- Displaying the tasks to be done and being notified of overdue ones
- Automating some of the work with additional plugins: [Templater](https://github.com/SilentVoid13/Templater),
  [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) and [Dataview](https://github.com/blacksmithgu/obsidian-dataview)

The content of the Daily note can be very rich and include:

- **Metadata** with tags
- **Navigation** box
- Month/year **progress widgets**
- Definition of the **ultimate task** of the day
- Reminder of **tasks** through a search filter, with an easy way to carry tasks over
- The **journal** itself
- Kendama practice
- Metrics on books (current page) and video games (time, win rate)

Examples of Daily note metadata used to track daily variables:

```text
energy_level_morning : 6
energy_level_evening : 7
mood_morning : sleepless
mood_evening : relaxed
walked : 400
working_place_morning : HOME
```

The Daily note's **navigation bar** lets you jump quickly from the previous daily note to the next one, to the corresponding week...  
You can add **progress bars** with the [Progressbar](https://github.com/zwpaper/obsidian-progressbar) plugin.

Going digital makes it possible to create **other types of periodic notes** besides the daily one.
For example, you can set yourself yearly goals (e.g. running a marathon), track their progress visually and then, once the period is over,
review it and define new goals. Hoani insists that opening and closing a period should be experienced as a ritual.  
To automate the creation of these various periodic notes, you can use the [Templater](https://silentvoid13.github.io/Templater/) plugin,
which adds a **templating** language to Obsidian that can execute **JavaScript** **functions**.
This plugin can preselect a template based on the name of the file being created.

## Conclusion

After demonstrating his **advanced use of Obsidian**, Hoani acknowledges that **getting started can take a while**,
and that it can be **difficult** to decide what to write down and, above all, **how to organize your vault**.
Hoani's advice is to stay disciplined, write down whatever you want, and make sure it stays fun and therefore never becomes a chore.
The slides are online:
[\[Devfest Nantes 25\] Révolutionnez votre prise de notes - du Bullet Journal à Obsidian](https://docs.google.com/presentation/d/1PGu22MX_v3q34QKaUvci7ug9hPScYXPSIjAyAhgfToY/edit)
(in French). Hoani's [GitHub repo](https://github.com/hcross/obsidian) makes his Obsidian templates public.

As for me, I have been **experimenting with Obsidian** for only **two weeks**, for purely personal use -
in fact, this post was written with the application.
I chose to start without installing a single plugin, to get a precise idea of what the software offers "out of the box".  
So far, the experience has been very pleasant: the user interface is polished, it is quick to pick up,
and writing notes in Markdown is particularly efficient.  
At work, however, I am sticking with **OneNote** for my note-taking: it integrates perfectly with the Microsoft 365 ecosystem
and takes advantage of **Copilot** for searching and summarizing content.

![Screenshot of the Obsidian 1.0 interface](Obsidian-screenshot-1.0-hero-combo.png)
