The design page has been divided into:

 * [User Experience](#user-experience)
   * [Sketch](#sketch)
   * [Research](#research)
   * [Paper prototype](#paper-prototype)
 * [User Interface](#user-interface)
   * [Mood board](#mood-board)
   * [Design system](#design-system)
   * [Layout](#layout)
 * [Further Design'ing](#further-designing)

The page will be improved as the project progresses through its different phases.

## User Experience

### Sketch

The **main screen** evolved to include 5 main elements:

 * Sidebar for context
 * Search bar
 * Input field for a new note
 * Notes
 * Groups

Preview of the evolution:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/sketches.jpg" title="Initial sketches for Notes app" width="270">

`Figure 1` Sketching for Notes app

These initial drafts explore various interface options but only keep focus on a few design elements and states, hence supporting the goal of this first design:

> Give a direction before starting the implementation.

*Notes*:

 * On mobile, the **main screen** is slightly different, and gives birth to additional screens to account for reduced screen estate.

 * The **input field** should be dynamic by default, on both mobile and desktop. Further usability tests should reveal if this feature is a good input model (automatic adjustment may be annoying 🤷🏻‍♂️).

 * Thinking about a **loading screen** with ghost elements allows to consider the empty layout and its progression towards plentiful **list** of notes.

 * Finally, additional notes were taken for **help** and shortcut sections to improve the experience.

The initial list of elements was much larger, log of April 24th:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/logs/log-01-2019-04-24.png" title="Mockup dynamic input (02)" width="270">

`Figure 2` Initial list of design elements.

The above sketches take inspiration from many contemporary apps used in 2017-19. The following research section explores some of those inspirations.

[Back to top ↑](#)

### Research

Before refining the previous sketch, popular apps used for note-taking or task management have been analyzed with regards to their user experience and user interface.

*Apps analyzed*:

 * *Notes* (iOS, macOS, Web)
 * *Evernote* (iOS, macOS, Web)
 * *Google Keep* (iOS, Web)
 * *Todoist* (iOS, macOS ~ Web)

*Notes*:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/analysis.jpg" title="Analysis notes" width="270">

`Figure 3` Analysis notes divided by apps.

#### Summary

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

#### App-Specific Lessons

*Notes' consistency*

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

[Back to top ↑](#)

### Paper prototype

> Create and test user interfaces quickly and cheaply!

#### Preparation

While drawing mockups, I had a better idea of the application with all its features. However, I started to realize that a careful and motivating approach to development would involve iterations. Before building all the features, I would go through a few steps. 🚀
 
From the [Analysis](Analysis#user-stories), I further detailed the user stories in order to group them into *epics*. This grouping can be found in [backlog.pdf](https://github.com/desmarais-patrick/notes/blob/master/assets/exports/backlog.pdf). These *epics* act as iterations for releasing the app incrementally during development. The first iteration is about basic editing, i.e. create, edit, delete and list notes. 😉

Building the backlog and its iterations, I started to realize that there is reasonable amount of work to just do basic editing. 😅 This exercise was really helpful, and I finally listed a few screens and components that will be first designed and developed. 😀

#### Drawing

Paper prototyping requires some planning and decisions.

*Two prototypes*:

 * Desktop
 * Mobile

*Five iterations*:

 * Basic editing
 * Recently deleted
 * Login
 * Organize
 * Long note-taking (desktop only)

I marked my window size for desktop, and I sketched the different components. Once sketches were completed, I took pictures, cut pieces of paper and prepared to run every user story.

[Notes App - Paper Prototype for Desktop](https://vimeo.com/334541709) on [Vimeo](https://vimeo.com)

Running such user stories was encouraging aobut design choices, but it also revealed very interesting questions. For example, the *Organize* iteration exposed confusion between filtering and adding groups to notes. Opening this concept, I divided a few more iterations just for those two features: filtering and adding to groups. This is not the only revelation, as buttons and labels were added while sketching and running the prototypes while analyzing every action in the app.

I later did the same for mobile.

#### Documentation

Notes taken during the prototype runs were documented as user flows for desktop and mobile:

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/paper-prototype-desktop-iteration-1.jpg" alt="Paper prototype on desktop - Iteration 1" width="270">

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/paper-prototype-mobile-iteration-1.jpg" apt="Paper prototype on mobile - Iteration 1" width="270">

`Figure 4 & 5` Paper prototypes as user flow for iteration 1.

#### Tests completed

Paper prototypes added confidence as to the foundation for this design. The first iterations are now clearer and the ground is set for building the user interface, later starting development.

[Back to top ↑](#)

## User Interface

While many iterations have been explored during the initial sketching, the user interface is concentrated into the first phase of development.

[Back to top ↑](#)

### Mood board

I created a collage of ideas from observation, using:

 * screenshots,
 * designs and illustrations,
 * quotes and inspirational movie scenes,
 * fonts and colour palettes.

*Disclaimer*: I don't own, nor did I ask for permission 😊, to use any of the pictures in the following mood board. I wish to respect the rights and ownership of these images, as found on Pinterest or Google Images, so please contact me in case of inappropriate use. My intention is to present my inspirations for creating a personal, homely user interface for the Notes app. Sorry if I offend anyone, I don't mean to steal or damage reputation of anyone.

<img src="https://raw.githubusercontent.com/desmarais-patrick/notes/master/assets/exports/mood-board.jpg" alt="Mood board" width="270"/>

`Figure 6` Mood board

*Notes for this mood board*:

> In Frank Chimero’s approach to his old website, he looks for a homely feeling, with many things to discover. I wish to reproduce such feeling with the Notes app and bring a personal twist. A new product name might help, some artistic colours and shapes too.

> In one of Frank Chimero’s article, Web Grain, he explains his inspiration from art to apply responsiveness to Web's natural grain. Adding more content when scaling up, naturally completing a bigger picture, vertical scrolling. In further UX iterations, I wish to see how this app could be made more vertical.

> The fonts I plan to use should be inviting to write and read. I aim for popular, well established fonts at first, such as Helvetica. I should plan further experiments with native fonts, well supported by the platforms, and easy to the eye when working long hours on such platforms.

> The colours of a notebook: blue lines, red margin line, yellow-white background with dark-grey pencil. Even a touch of ink, a drop of ink on the background might bring a cool effect. The graphic could be pencil-drawn too to express the basic aspect of the first iteration.

> As the product will evolve, I wish to explore crafting my own font and incorporating more colours. Movie inspirations from Pixar (*Up* and *Moana*), movie/game inspirations (*Transistor* and *Spiderman into the Spider-Verse*), nature patterns and colours…I have many cool exercises in mind!

[Back to top ↑](#)

### Design system

I started working on a design system to assemble colours, fonts and components. It's basic for now, but it should grow over the next phases, along with the complexity of the project.

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/ui-design-system.jpg" alt="Design system" width="270"/>

`Figure 7` Design system

[Back to top ↑](#)

### Layout

This is just the first layout for desktop, but it gives an idea of the direction for developing the interface.

<img src="https://github.com/desmarais-patrick/notes/blob/master/assets/exports/ui-write-screen.png" alt="Write screen on desktop" width="270"/>

`Figure 8` Write screen on desktop

*Notes*

 * Logo feels out of place in the left column. ⚑
 * Curious about integrating the graphic that will replace the right demi circle. 🤔
 * Bin on the right is the only element with a gradient. 😕
 * Border in the back button is too emotional. 😛

I realized the difficulty in building a simple, balanced user interface. I imagined more details and harmony after assembling the mood board, but this is a good basis for the first iteration: simple, with room for improvement and feedback!

[Back to top ↑](#)

## Further Design'ing

In later steps of this project, more design methods will be explored:

 * Revised mood board..to explore a colourful, personal touch.
 * Complete design system and layouts..to plan more consistency and alignments.
 * User flow with layouts..to explore user steps towards achieving goals in the app.
 * Animation notes..to explore transitions with tools such as Framer and Flinto.

The design documentation should be a constant progress, a terrain for practice and experimentation. Design is for artists that present themselves to work everyday, though there comes time for materialization. Let's go to coding.

[Back to top ↑](#)


⎘ Next page: [Architecture](Architecture)