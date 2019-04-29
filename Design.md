## Outline

 * [User Experience](#user-experience)
   * [Sketch](#sketch)
   * [Research](#research)
   * Paper prototype
   * Digital wireframes
   * User flows (with wireframes)
   * Animation notes (functional)
 * User Interface
   * Mood board
   * Design system
   * Layouts (Web desktop & mobile)
   * User flows (with layouts)
   * Animation notes (look & feel)

⌐

## User Experience

### Sketch

For the **main screen**, sketches have evolved to include 5 main elements:

 * Sidebar for context
 * Search bar
 * Input field for a new note
 * Notes
 * Groups

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-notes-01.png" title="Mockup Notes (desktop, 01)" width="270">
<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-desktop-01.jpeg" title="Mockup Notes (desktop, 02)" width="270">

Figures 1 & 2: Mockups on desktop.

On mobile, the **main screen** is slightly different, and gives birth to additional screens to account for reduced screen estate.

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-mobile-01.png" title="Mockup Notes (mobile, 01)" width="270">

Figure 3: Mockups on mobile.

The **input field** is planned to be dynamic by default, on both mobile and desktop. Further usability tests should reveal if this feature is a good input model (automatic adjustment may be annoying 🤷🏻‍♂️).

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-full-note-01.png" title="Mockup dynamic input (01)" width="270">
<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-full-note-02.png" title="Mockup dynamic input (02)" width="270">

Figures 4 & 5: Mockup for dynamic text input.

Thinking about a **loading screen** with ghost elements allows to consider the empty layout and its progression towards plentiful **list** of notes.

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-splash-01.png" title="Mockups from empty to full notes" width="270">

Figure 6: Mockup from empty to full notes.

Finally, additional notes were taken for **help** and shortcut sections to improve the experience.

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/hand-sketches/mockup-extra-01.png" title="Mockup for help and shortcuts" width="270">

Figure 7: Mockup for help and shortcuts.

These initial drafts present only a few elements, hence support the goal of this first design: give a direction before starting the implementation.

The initial list of elements is much larger, as it can be found in the log for April 24th:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/logs/log-01-2019-04-24.png" title="Mockup dynamic input (02)" width="270">

Figure 8: Initial list of elements considered for design.

The previous sketches have drawn inspiration from many contemporary apps used in 2019, some of which are part of the research in the following section.

[Back to top ↑](#)

⌐

### Research

Before moving forward with a version 2 of the design, I analyzed a few applications with regards to their user experience. A few notes have been taken for the following apps:

 * *Notes* (iOS, macOS, Web)
 * *Evernote* (iOS, macOS, Web)
 * *Google Keep* (iOS, Web)
 * *Todoist* (iOS, macOS ~ Web)

They are popular tools used for note-taking or task management.

---

✪ **Attachments**

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/analyze-app/notes-ios-01-2019-04-25.jpg" title="Analysis notes for Notes app on iOS" width="270">
<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/analyze-app/todoist-desktop-01-2019-04-26.jpg" title="Analysis notes for Todoist app on macOS" width="270">

Figure 9 & 10: Sample analysis notes.

Other analysis notes can be found in repository: [notes/assets/analyze-app/](https://github.com/desmarais-patrick/notes/tree/master/assets/analyze-app).

---

✪ **General Notes**

*Impressive quality!* 👌

These apps are particularly well crafted in terms of design and experience! I can only deduce an impressive amount of skill, time and effort into building such quality apps.

 * Information hierarchy is consistent from mobile to desktop.
 * Alignment and grouping often support a simple models for writing or organizing.
 * Light animations support user actions.
 * Secondary, rich features, particularly on native platforms, integrate the use of sharing and camera.
 * Searching notes is efficient and clearly organized into many states.
 * Loading time is low.
 * Empty states include help notices and fun graphics.

All these apps explore different viewing flexibility. *Evernote* offers the most options with vertical versus horizontal, cards or lists, as well the info amount. *Google Keep* offers stack over grids. And *Notes* and *Todoist* offer the popular two-column option: compact list and detail. 📐

While similar in their approach for clarity and simplicity, every app has a recognizable identity. 👌

🤔 Can I build a simple app, in 12 weeks or so, maybe not competing with such level of quality, but decent enough so that I could at least use it and bring some unique identity?

--

*Writing center, organize second*

While the information hierarchy first reveals how notes (or tasks for *Todoist*) are organized into groups (whether folders or notebooks or labels or projects), all layouts are geared towards writing before organizing.

 1. User opens the app.
 2. User is presented within last group.
 3. User reads a list of notes/tasks (or changes group to see another list).
 4. User enters a new note/task.
 5. User qualifies that note/task with a group.

This is very logical, and also efficient in space as the flow and mode is unique for writing and organizing. Only sections such as Settings are reserved a new layout to approve automatic behaviours or account information.

There is an opportunity to augment the organization through another perspective. As I write this, I remember the uneasy feeling when switching perspective in the *Eclipse* integrated development environment 😰. Switching perspectives meant losing references to common menus, now hiding with 20 more (new?) menus.

🤔 Could there be a way to augment organization, to a point almost as equal as writing, without creating an uneasy disruption?

--

*Mobile means many screens* 📱📱📱

Mobile devices force user to focus on one task, requiring extra steps to switch between groups or qualify the content upon which they're viewing. For example, from the notes list (1), one can go to the organization list (2) or a note's detail view (3). From detail view, one can edit (4) or choose a group to organize this note (5). These five screens are embedded in one screen on desktop. Hence, clear and consistent navigation is key to understand where we are on mobile. 🚏

While the information hierarchy is conserved as compared to desktop versions of these apps, design decisions concerning the elements' priority on screen is expected. Navigation and actions are generally kept on top or bottom, content (whether list or detail) is center.

🤔 Creating a good information hierarchy, thinking of both desktop and mobile aspects, is key to building a responsive design.

---

✪ **App-Specific Lessons**

*Notes's consistency*

Desktop and mobile apps are my favorite for writing notes. Organizing notes is simple, using folders; hence, bringing more organization flavour makes sense for my use cases of note-taking. The experience between desktop and mobile seemed like one (I'm only so used to it I guess). Web experience proved interestingly different, as one with less of the rich secondary features, leaner.

Analyzing the app helped me uncover many features secondary to writing notes, especially concerning attachments. While testing the scanning of documents, recording sketches for this Wiki failed miserably ("Unknown error" losing my 12 scans 😢). I reverted to using *Evernote*'s *Scannable* app. 😅

> I realized that robustness is quite important. Particular tests about synchronizing and saving will be key to avoid losing any important information. Losing scans still on the table isn't as bad as losing notes after a synchronization. ⚠️

--

*Evernote's flexibility*

Desktop app includes so many view options. My guess is it's to accommodate any user's preference and screen size. It's really cool to experiment to see what is my personal preference on my device.

Comparing with the Web version of *Evernote*, as well as *Notes*'s and *Todoist*'s, I noticed I prefer the simple and clean alignment of a rigid layout.

I realized that a simple layout, with clear alignment and groupings reduces time to absorb the interface; however easier to analyze, implementing one layout, before any viewing options, also seems a first step...unless an organization perspective could be considered later.

> While reviewing this app, slightly overwhelmed by the amount of features involved and the level of flexibility reached at so many levels, I realized that I could differentiate the building of this app for developer-designers who would like to easily maintain and deploy their own versions. While this sounds like an escape from a real app, tailored for any type of user, I am ready to accept the limitations of a personal layout. This will allow me to concentrate on delivering a first version, limit the cost of maintenance and reach a quality for testing the app for me first.

--

*Google Keep's engineering 🎩*

Google Keep has the most different layout, and its engineering towards managing cards on screen is really cool. One can drag-and-drop cards to re-order, and animation guides where the card will land. The speed in which this action takes place is astounding. 🤩

While this behaviour is cool to experience, I attempted to group similar elements together, in a column, or close to each other, but the automatic re-ordering just brought more chaos to my Keep. 😕 I realized that I prefer light animations and linear-compact layouts to keep my notes organized in contiguous groups, and that ordering doesn't seem obvious, a hard problem. 😓

> Manual vs. automatic ordering. A challenge to solve! 😜

--

*Todoist's Space* ◻️

The careful alignment, the null space. The layout breathes on desktop. The use of graphics when empty is a nice touch, and help notice when no results or creating new projects open to the documentation. There is much to inspire the look & feel. 👩‍🎨

Destructive actions must be confirmed. Information hierarchy is consistent between mobile and desktop. Colors and fonts support clarity and priority of information (ex. stats are smaller and grey). The rules are followed! 💎

Drag-and-drop feature to help re-order and review the hierarchy of projects or tasks is inspiring. This engineering on the Web doesn't seem obvious, but the result allows for easily re-organizing elements over time, for example when project finishes or priorities change.

> I am ambivalent if such effort investment for drag-and-drop is worth it for a first version. Will I want to compile a new version every time the organization of groups changes? Ordering flexibility...

---

### Wireframes no. 2
### Paper prototype
### Wireframes no. 3
### User flows
### Animation notes

[Back to top ↑](#)

⌐

## User Interface

### Mood board
### Design system
### Layouts
### User Flows
### Animation notes
