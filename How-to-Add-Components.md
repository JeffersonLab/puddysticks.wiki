## Prerequisites
1. Comfortable with web development including JavaScript and Cascading Style Sheets (CSS)
1. Familiar with [Svelte](https://svelte.dev/) framework.  There is a nice [tutorial](https://svelte.dev/tutorial/basics) that could help.

## Add a new Data Source
1. Create a new Svelte component and place it in the _datasources_ directory.
1. Create a new data provider Svelte component for each widget that will use your new data source and place them in the _dataproviders_ directory. The naming convention for new data providers is: {data source name}{widget name}.svelte.
1. Update the _widgets.js_ file to reference any new data providers you have created.