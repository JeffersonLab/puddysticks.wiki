## Organization
Puddysticks is a [Single Page Application (SPA)](https://en.wikipedia.org/wiki/Single-page_application), so content is added dynamically client side instead of fetching new pages from a server.  The minimal install is a static web site, so it does not require any dynamic server generated content.   Once you add data sources like [epics2web](https://github.com/JeffersonLab/epics2web) then external servers are queried for data.

The application leverages [Svelte](https://svelte.dev/), a compile-time reactive framework, to improve developer experience while maintaining a high level of performance for users.  The software is built and packaged using nodeJS / NPM, and at build time the Svelte language code is compiled into combined and minified JavaScript and CSS.  

Reactive programming is a convenience provided by frameworks to developers and it has a cost compared with imperative programming.  This cost is paid only at compile time with Svelte and at run time the client browsers only see optimized imperative commands.  This is in contrast to many popular frameworks which have large runtimes that must be downloaded and executed client side to provide reactivity for developers.

## Future Work
The next step is to promote Puddysticks to a [Progress Web Application (PWA)](https://en.wikipedia.org/wiki/Progressive_web_applications).  We can do so using [Sapper](https://sapper.svelte.dev/).  This would improve the user experience even further by putting more emphasis on caching, offline content, progressive enhancement, and Search Engine Optimization (SEO).