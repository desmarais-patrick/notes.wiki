## Outline

 * [Context](#context)
 * [Research and inspiration](#research-and-inspiration)
 * [Proposed solution](#proposed-solution)
 * [User stories](#user-stories)
 * [Non-functional requirements](#non-functional-requirements)

⌐

## Context

I really like taking notes to digest what I read or listen, what I watch or study. 📝 I've been looking to organize my digital notes as they live now in different apps: Notes on iOS, Evernote, Google Keep, Google Drive, etc. Hence, the Notes project. It aims to centralize those writings and organize them into groups in order to keep what's most important. 💡

Example notes:

 * Study scribbles 🔍
 * Questions & lessons ❔
 * Reminders ⏰
 * Memories & victories 🏆
 * Contacts 😃
 * List of movies to watch 📽
 * Quotes or movie dialogues 👌
 * Checklists ✅

Hence, I use notes as a first repository, a bit like a "brainstorming center" to capture thoughts and ideas. Sometimes, notes are consulted back, to find missing details of memory. Notes can be merged with other notes of a common "group" to form stronger ideas. Notes are kept to write documents, incorporate into projects or exercise putting thoughts into words. Finally, notes can be deleted when ideas are not worth pursuing further.

This Notes project is also an opportunity to experiment with programming and design. 🤓

⌐

## Research and inspiration

Existing solutions for note-taking are numerous. The following three applications caught my attention:

 * *Notes* by Apple
 * *Evernote* by Evernote
 * *Google Keep - Notes and lists* by Google

The following analysis reveals nice features ✨, as well as both pros 👍 and cons 👎 when it comes to organizing my notes.


### *Notes*

This is the app I use the most for note-taking. This app is already included in iOS and MacOS platforms.

<!-- TODO Add a drawing of the app's interface on desktop. -->

Features include:

 * Note creation and editing and deleting
 * Adding and browsing attachments
 * Organize in folders
 * Offline viewing
 * Auto-syncing
 * Tracking recently deleted notes
 * Locking a note
 * Rich formatting, tables and checklists
 * Collaboration
 * Export note to another app

The list view is compact and clean. The title is automatically read as the first line of a note. While the rest of the note can be previewed next to an intelligent date format, it doesn't contain much more information for long notes. A preview image can be found in the list view for notes with attachments.

This is my preferred app, and while it doesn't include organizing notes into groups, it is simple, it opens with writing first, and it allows to organize using folders.


### *Evernote*

I really like the company vision and dedication for this tool.

<!-- TODO Add a drawing of the app's interface on desktop. -->

This app has similar features to *Notes*, and it adds with:

 * Tagging
 * Shortcuts to order list of notes
 * Browser extension

This app includes many interesting features. Tagging is possible for organizing notes one by one. Tags are secondary to note-taking or organizing by notebooks. To go offline or get more storage than 60MB per month, we need to go premium, which requires to pay 6-10$ CAD per month.


### *Google Keep*

Google Keep prefers a card-view interface, instead of a list. Labels and colors instead of folders.

<!-- TODO Add a drawing of the app's interface on desktop. -->

Collaboration is done using Google Drive, and an interesting drawing feature is included to write notes by hand using a tablet, similar to the feature in *Notes* and *Evernote*.

While the approach is fresh and different, I prefer the compact-list approach. While organizing seems the most advanced compared to *Notes* and *Evernote*, I had difficulty to keep things clean and in order with both labels and colors. Like the other apps, the flat structure of labels (one, top level list) is limiting if we seek to organize further how labels relate to each other. For example, dimensions of time (short-, medium- and long-term) could be grouped together to qualify a note with an action and easily switch between groups of time. The same for a place or a type. But then is that still a note, or now a project, a recurrence, an objective, a list?

⌐

## Proposed solution

### Features

Following this research, here are some inspiration for the proposed solution:

 * Focus on **writing first**, bringing a **simple and clean** experience as in *Notes*.
 * Use a **snippet (semi-compact) list view** such as in *Evernote* to see more notes on screen, in an ordered way, with smart date and tags.
 * Use **labels** to organize notes such as *Evernote* and *Google Keep*, and to facilitate choosing more than one label at a time by browsing or typing them.

To further organize notes, I should experiment with a **two-level labelling structure**, including colors.

As *Notes* and *Evernote* and *Google Keep* outline, and as my experience using these tools outline, basic features for a note-taking include:

 * Create, read, list, edit, delete textual notes.
 * Support for offline mode.
 * Undo mechanisms, such as a *Recently Deleted* section and return to previous label states.


### Design

Drawing from features, here is a mockup of the main user interface for the proposed solution:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/notes-app-mockup-1.png" width="400" />

Figure 1: Notes app mockup


### Architecture

Here is a simple diagram of the architecture used for building the proposed solution as a Web application:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/notes-app-architecture.png" width="400" />

Figure 2: Notes app architecture

⌐

## User stories

### Project-oriented

 * As a manager, I want to create a **schedule** in order to complete project within 10 to 12 weeks.

 * As a manager, I want to **estimate** and track time to complete tasks in order to improve estimation skills and adjust plan to meet schedule objectives.

--

 * As a developer, I want to design the **system architecture** with clear responsibilities in order to plan each system component implementation.

 * As a developer, I want changes to be **tested automatically** when pushed before production in order to develop a quality solution.

 * As a developer, I want to be able to **test performance** of the API in production in order to fine-tune the implementation for better performance.

 * As a developer, I want to **create releases** for stage or production using automated tools in order to develop efficiently, with minimal errors.

 * As a developer, I want to **test in production** in order to uncover issues when a new release is published.

--

 * As a designer, I want to draw **mockups**, including animation and keyboard-shortcut specifics, in order to give a direction for the experience using this app.

 * As a designer, I want to build one **user flow** for note-taking, another for organizing, in order to give an idea of the navigation and interaction within the app.

 * As a designer, I want to create a **mood board** in order to capture fonts, texts, colors, layouts that will inspire the look-and-feel for the app.

 * As a designer, I want to build a simple **design system** in order to provide consistent components to use in the design before development.

 * As a designer, I want to design the interface **layouts** with specifications for both desktop and mobile in order to communicate details to develop the app.

### Feature-oriented

 * As a user, I want to **create** a note and enter its content in order to take notes.

 * As a user, I want to see my **list** of notes in order to see what I've entered.

 * As a user, I want to **read** a note in order to review its content.

 * As a user, I want to **edit** and **delete** notes in order to correct typos, add more details or clean notes.

 * As a user, I want to **search** notes using keywords in order to filter list of all notes.

 * As a user, I want to see a **list** of groups in order to browse notes by group.

 * As a user, I want to **group** notes together in order to organize them within one or more group.

 * As a user, I want to **login** and **logout** in order to access my notes and keep them private.

 * As a user, I want to view, edit and create notes **offline** in order to consult them on-the-go.

 * As a user, I want to **synchronize** notes when going online in order to continue taking notes when Internet connection is available.

 * As a user, I want to **undo** deleting a note in order to revert this action made by mistake.

--

Note that no user stories have been created for creating or editing **groups**, nor **signing up**. These features are important for customizing the app based on user preferences. The additional complexity in designing and developing such features require more time and effort, and they should be considered in the next phases for this project.

⌐

## Non-Functional Requirements

No critical bug should be found, causing the app to be unusable or the server inoperable.

For security reasons, the number of characters per note should be limited to 100 000. Let's see if 100KB is too low limit.

For performance, pages should load on average in less than 1 second. API calls should return values on average in less than 100ms.

