Outline:

 * [Context](#context)
 * [Research and Inspiration](#research-and-inspiration)
 * [Proposed Solution](#proposed-solution)
 * [Use cases](#use-cases)
 * [Non-functional requirements](#non-functional-requirements)



## Context

I really like taking notes to understand what I read or consult, what I watch or study. 📝 I've been looking to organize notes as they live now in different apps: Notes on iOS, Evernote, Google Keep, Google Drive, etc. Hence, the Notes project aims to centralize those writings and organize them into groups in order to keep what's most important . 💡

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



## Research and Inspiration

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
 * Rich formatting including tables and checklists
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

While this app includes many interesting features, it requires to open every note to tag them. Tags are secondary to note-taking or organizing by notebooks. Moreover, offline and more storage are premium features requiring to pay 6-10$ CAD per month.


### *Google Keep*

Google Keep prefers a card-view approach, as well as labels and colors instead of folders.

<!-- TODO Add a drawing of the app's interface on desktop. -->

Collaboration is done through Google Drive, and an interesting drawing feature is included to write notes by hand using a tablet.

While the approach is fresh and different, I prefer the compact-list approach. While the organization seems most advanced compared to *Notes* and *Evernote*, he labelling helps in the organization of notes; however, I had difficulty to work with a parallel system of labels and colors. The flat structure of labels is limiting when thinking in terms of super labels such as time, place or type.



## Proposed Solution

### Features

Following this research, comparing with my note-taking habits, here is an outline of the features that the proposed solution aims to fulfill:

 * Focus on **writing first**, bringing a **simple and clean** experience as in *Notes*.
 * Use a **snippet (semi-compact) list view** such as in *Evernote* to see more notes on screen, in an ordered way, with date and tags.
 * Use **labels** to organize notes such as *Evernote* and *Google Keep*, and to facilitate choosing more than one label at a time by browsing or typing them.

To further organize notes, the proposed solution can go deeper with a **two-level labelling structure**, including colors.

Other features, that may appear as basic compared to other note-taking apps, include:

 * Create, read, list, edit, delete
 * Offline mode
 * Undo mechanisms, such as a *Recently Deleted* section


### Design

Drawing from features, here is one mockup of the main user interface for the proposed solution:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/notes-app-mockup-1.png" width="400" />

Figure 1: Notes app mockup


### Architecture

Here is a simple diagram of the architecture used for building the proposed solution as a Web application:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/notes-app-architecture.png" width="400" />

Figure 2: Notes app architecture



## Use Cases


## Non-Functional Requirements

