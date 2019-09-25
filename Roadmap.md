## 0.2.x (pre-release)
**Goal**: "Almost not terrible"
- [X] Add epics2web data source
- [X] Create application logo/icon
- [X] Add theming support and fix default component styles
- [X] Polish builder interface (not perfect, but not awful either)
- [ ] Fix remove component action so it results in tree selection change
- [ ] Fix random number generator data provider frequency property change so it takes effect immediately (must save and re-load now)
- [ ] Add property datatypes to component registry so that form controls can be customized (example: checkbox for booleans)
- [ ] Fix display should default to not having edit drawer open (but perhaps configurable to open upon load for blank and templates)
- [ ] Random Number Generator should allow "channels" so that random numbers can be synced across multiple components
- [ ] Copy, Cut, and Paste Actions needed
- [ ] Can opening a local file update URL (History API) for bookmark-ability / ability to reload?  Need to investigate if reloading page can automatically read local file (security controls might prevent this).
- [ ] Show outline around widget in main display if selected in sidebar tree?
- [ ] Ability to dynamically create new widgets by composing them from other widgets?
- [ ] <strike>Add browse for remote files</strike>
- [ ] <strike>Fix templates to be useful</strike>
- [ ] <strike>Add save remote files (pre-requisite is login, also not implemented)</strike>
- [ ] <strike>Add recent files tracking (Local Storage?)</strike>

## 0.1.x (pre-release)
**Goal**: "Initial proof-of-concept"
- [X] Learn Svelte basics
- [X] Create a few components (Panel, Label, Gauge, Indicator)
- [X] Create a few data sources (Static, RNG)
- [X] Provide ability to open/view/save JSON file representing control system display
- [X] Provide ability to add/remove/reorder components in display
- [X] Provide ability to edit component properties in display
