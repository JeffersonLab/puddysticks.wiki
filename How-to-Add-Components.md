## Prerequisites
1. Comfortable with web development including JavaScript and Cascading Style Sheets (CSS)
1. Familiar with [Svelte](https://svelte.dev/) framework.  There is a nice [tutorial](https://svelte.dev/tutorial/basics) that could help.

## Add a new Widget
1. Create a new Svelte component and place it in the widgets directory.  Your new widget should follow the [Widget API](#WidgetApi).
1. Create a new data provider Svelte component for each data source you want your new widget to support and place them in the dataproviders directory. The naming convention for new data providers is: {data source name}{widget name}.svelte.
1. Choose a free icon from the Font Awesome library for your new widget and place it in the icons directory. The icon is used by the display builder model navigation tree.
1. Update the widgets.js file to reference your new widget and to specify data providers and default properties and icon

## Add a new Data Source
1. Create a new Svelte component and place it in the _datasources_ directory.  This new component should follow the [Data Source API](#DataSourceApi).
1. Create a new data provider Svelte component for each widget that will use your new data source and place them in the _dataproviders_ directory. The naming convention for new data providers is: {data source name}{widget name}.svelte.
1. Update the _widgets.js_ file to reference any new data providers you have created.

<a id="WidgetApi"></a>
## Widget API
The Svelte development model favors composition over inheritance so there is no Svelte component to extend or JavaScript object to otherwise inherit an API from.  However, the implicit convention is that a widget can expect two parameters:

| Parameter  | Description                                                                           |
|--------|---------------------------------------------------------------------------------------|
| config | object containing widget configuration as provided by display file or widget defaults | 
| data   | object containing widget data as provided by a data source |

Your Svelte component should therefore contain the following lines:

```
export let config;
export let data;
```

## Reserved Widget Property names
The config object passed to widget constructors can contain anything, but a few property names are reserved:
| Parameter    | Description                   |
|--------------|-------------------------------|
| name         | used internally: matches the name of the widget (widget type) |
| dataprovider | used internally: stores selected data provider and the data provider configuration |
| id           | used internally to uniquely identify a widget, generated dynamically on load and removed before saving an output file | 
| par          | used internally to quickly traverse hierarchical display model in reverse by parent, generated dynamically on load and removed before saving an output file |

<a id="DataSourceApi"></a>
## Data Source API
Data sources should generate events containing data.  This can be done in Svelte with createEventDispatcher.  There might be multiple different types of events, perhaps one for value changes and one for metadata changes.  Widget configuration can optionally contain data provider configuration, which often is passed to data sources.  Your new data source should expect one parameter:

| Parameter  | Description                                                                           |
|--------|---------------------------------------------------------------------------------------|
| config | object containing widget configuration as provided by display file or widget defaults | 

Your Svelte component should therefore contain:
```
import { createEventDispatcher } from 'svelte';
export let config;
```