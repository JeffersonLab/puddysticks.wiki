## Prerequisites
1. Comfortable with web development including JavaScript and Cascading Style Sheets (CSS)
1. Familiar with Svelte framework. There is a nice tutorial that could help.

## Steps
1. Create a new Svelte component and place it in the _widgets_ directory
1. Create a new data provider Svelte component for each data source you want your new widget to support and place them in the _dataproviders_ directory.  The naming convention for new data providers is: _{data source name}{widget name}.svelte_.
1. Choose a free icon from the [Font Awesome](https://fontawesome.com/icons?d=gallery) library for your new widget and place it in the _icons_ directory.  The icon is used by the display builder model navigation tree.
1. Update the _widgets.js_ file to reference your new widget and to specify data providers and default properties and icon