The architecture page has been divided into:

 * [Systems overview](#systems-overview)
 * [Client application modules](#client-application-modules)
 * [URL routes](#url-routes)
 * [API routes](#api-routes)
 * [API server modules](#api-server-modules)
 * [Data model](#data-model)
 * [Tools and software](#tools-and-software)
 * [Further architecture'ing](#further-architectureing)

The page will be improved as the project progresses through its different phases.

## Systems Overview

The client app will send a secure request to an endpoint. This endpoint will redirect each request to either:

 * Static file server
 * API server
 
Web application files, such as HTML, CSS and JavaScript files, will be available through the the static file server.

API server gives access to the application data stored on a database system. This API server contain the logic to translate stored data to the client.

<img src="/desmarais-patrick/notes/blob/master/exports/architecture/systems-overview.svg" width="600" alt="Client-server architecture">

[Figure 1](/desmarais-patrick/notes/blob/master/exports/architecture/systems-overview.svg) Client-server architecture.

Using Google Cloud services, the architecture looks like:

<img src="/desmarais-patrick/notes/blob/master/exports/architecture/systems-overview-with-google-cloud.svg" width="600" alt="Client-server architecture with Google Cloud">

[Figure 2](/desmarais-patrick/notes/blob/master/exports/architecture/systems-overview-with-google-cloud.svg) Client-server architecture with Google Cloud.

While a local development environment might use an NGINX or Python development server to redirect URLs to local servers for the API and static files. Moreover, the Google Cloud SDK offers a Google Cloud Datastore Emulator (for now in beta) to completely work remotely.

[Back to top ↑](#)

## Client Application Modules

The client application is divided into multiple layers.

 * App layer orchestrates the initialization and instantion of all objects.
 * Communication layer handles requests with API server.
 * Model layer transforms server responses into objects.
 * Controller layer applies logic to translate model into the interface.
 * View layer handles the presentation for desktop and mobile layouts.

While the following Model-View-Controller architecture could be used on many platforms, it's first planned for Web:

<img src="/desmarais-patrick/notes/blob/master/exports/architecture/client-app.svg" width="600" alt="Client application modules">

[Figure 3](/desmarais-patrick/notes/blob/master/exports/architecture/client-app.svg) Diagram of client app modules.

[Back to top ↑](#)

## URL Routes

General URL routing will follow the following rules:

| URL         | Description                   |
|-------------|-------------------------------|
| `/static/*` | Returns app source files.     |
| `/api/*`    | Reserved for API server.      |
| `/*`        | Returns HTML page.            |

On the client-side, URLs displayed on the browser will signify the following screens:

| URL                    | Screen                                           |
|------------------------|--------------------------------------------------|
| `/`                    | Home page, Write screen on desktop.              |
| `/write/`              | New Write screen.                                |
| `/write/{id}/`         | Write screen for note `id`.                      |
| `/list/`               | List screen with default ordering, at index 0.   |
| `/list/#{id}`          | List screen at note `id`.                        |
| `/about/`              | About screen with information about project.     |
| `/keyboard-shortcuts/` | Keyboard shortcuts, useful on desktop.           |

In the next iterations, more URLs will take form to allow users to bookmark the app for returning later.

🤔 Question: Could I render pages or components on the server instead of returning the same `index.html` page? A front-end server might be helpful, and maybe ones for different platforms to optimize requests and responses.

[Back to top ↑](#)

## API Routes

A REST API has been described using the Swagger specifications. See [api.yaml](/desmarais-patrick/notes/blob/master/exports/architecture/api.yaml).

Pending deployment, the API may be viewed by copy-pasting `api.yaml` content to the online [Swagger Editor](https://editor.swagger.io/).

[Back to top ↑](#)

## API Server Modules

The API server holds the logic for accessing the application data.

As the logic complexity grows, new model and controller classes will join `NoteController` and `NoteModel` to help the router answer server requests. Similarly, database driver implementations can be added easily following the `DatabaseDriver` interface.

<img src="/desmarais-patrick/notes/blob/master/exports/architecture/api-server.svg" width="600" alt="API server module diagram">

[Figure 4](/desmarais-patrick/notes/blob/master/exports/architecture/api-server.svg) API server module diagram with annotations.

[Back to top ↑](#)

## Data Model

The database model helps visualize the fields for the main collection of this database: `notes`.

<img src="/desmarais-patrick/notes/blob/master/exports/architecture/database-model.svg" width="600" alt="Data model">

[Figure 5](/desmarais-patrick/notes/blob/master/exports/architecture/database-model.svg) Data model.

Handling group and delete actions will bring interesting questions to prioritize performance, readability and maintenance.

[Back to top ↑](#)

## Tools and Software

This section surveys different tools and software to help build the proposed design and architecture.
It has been divided into:

 * [Tools](#tools)
 * [Platforms](#platforms)
 * [Technologies and frameworks](#technologies-and-frameworks)

More choices will be taken during development, keeping in mind that less tools might help keep a simpler approach to building software.

### Tools

*Integrated development environments (IDEs)*

 * VIM
 * Sublime
 * Atom
 * Visual Studio Code
 * IntelliJ Webstorm ($)

For its light aspect, *Visual Studio Code* seems a good option.

### Platforms

*Cloud platform*

Following preliminary research, *Google Cloud* has been chosen based on pricing and curiosity, having already worked with Amazon Web Services.

### Technologies and Frameworks

*Server technology*

For the API server, many technologies and frameworks come to mind:

 * Node.js technology (JavaScript)
 * Apollo platform (JavaScript)
 * Spring framework (Java)
 * Django framework (Python)
 * Echo framework (Go)

Being more familiar with *Node.js*, though not its latest versions and ECMAScript features.

Future iterations could explore other frameworks and programming languages to compare with this initial choice.

*Client technology*

For the Web client, many technologies and frameworks come to mind:

 * JavaScript
 * Apollo platform
 * React.js
 * Vue.js
 * Angular

Being more familiar with *JavaScript*, though not the latest ECMAScript features.

Future iterations should, similarly to server technology, explore other platforms to compare with this initial choice.
More platforms (iOS, Android, macOS) will also reveal other technologies and frameworks to compare with the Web.

[Back to top ↑](#)

## Further architecture'ing

*API design*

Reading Swagger guide on API design, and reviewing the live API of Spotify and its documentation, I noted many improvement points and research points:

 * Include pagination object (total number of items, positions of notes) when returning collections such `GET /notes`. See code example below with `limit`, `offset` and `total` properties.
 * Offer tailored responses such as the `ApiResponse` definition for errors and successful operations.
 * Review documentation names, those used in the definitions to be more consistent with REST method names.

A few research points:

 * Rate limiting, response status `429`, `Retry-After` header.
 * Date formats, see ISO-8601 about UTC format. (Use microseconds? For testing?)
 * Replace query parameters to simple words such as `offset` and `limit`.
 * `E-tag` header and caching, response status `304`.
 * Retrieve labels in another language using `locale` and `country` query parameters instead of returning everything.
 * Response objects include `type` property field, even though objects only have one level and the URL already tells the type of resources sought.
 * Identifiers are hash string literals instead of numbers.
 * Links to interface and API resources within the response. Auto-discoverable API. See code example below with `href` properties.

Example response with links to interface and API resources:
 ```
 {
     "notes": {
         "href": "https://to-interface-screen-of-collection/",
         "items": [
             {
                 "href": "https://to-interface-of-item/",
                 "...": "..."
             }
         ],
         "limit": 20,
         "next": "https://api-request-to-next-page-with-query-params-set",
         "offset": 0,
         "previous": null,
         "total": 31
     }
 }
 ```

*Data Model*

As deducted from Spotify's API design, I noticed how the song's duration is returned in the API. Hence, one can know how long a song without downloading the file.

 * Should we store the number of non-empty (new)lines with notes, even though this calculation can be deducted from the text field?
  * Risk of data inconsistency, though one real source of truth.
  * Duplicate data, storage and maintenance inefficiencies.
  * Fast calculations with low storage footprint.
  * (Being tempted to make a mistake, learn from it. Being tempted to validate a principle learned in school, see what happens.)


*Caching strategy*

While the first iteration consider low usage, low number of users, a caching strategy might be helpful when anticipating returning users or long-time usage.

 * When to clear/nuke the cache? In a distributed setting?
 * Is polling database for last change a good compromise?


*Development, deployment setup*

 * How to write automated tests? To which degree?
 * How to handle exceptions to facilitate debugging?
 * How to publish a new release?
 * What version semantic to use?

*Production tests*

When deploying an app from development to stage, from stage to production environments, production tests (probably end-to-end) help detect issues about the API or client application.

 * How to monitor errors in production? Ex. Sentry.io.
 * How to monitor 

*Logs*

Record usage logs about the application, in order to better understand what are common operations and how we can optimize the system, the experience.

*Performance statistics*

Recording how much time a request takes, how much time a page takes to load on a device or browser. These metrics can help se the impact of a modification, especially when deploying a new version of the application.

 * How to connect to machine and see CPU or memory spikes?
 * How to receive alerts when application behaves badly?

[Back to top ↑](#)
