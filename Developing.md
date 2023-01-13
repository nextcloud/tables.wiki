Here's some stuff good to know as an developer for this app.

# Frontend

## VUE - Folders and their usage

### pages
This is the top level for output. It will glue all the necessary things together.
Used content in here are typically sections.

### sections
Sections are small page. But a page can hold multiple sections.
Sections can be repeated, but only a few times otherwise it would be a partial.
Sections handles their business itself. Emitted triggers are possible.

### partials
Very small content, that will be used very often.
Partials emit actions, but will never run business outside the partial itself.

### modals
Modals feature some actions that can (maybe) triggered from everywhere. That's why we collect these one right here on the top level.
Modals can run business itself, if the needed triggers can be fired out of this module!
So if a change can be updated by the store or the super component by emitting an event, it's fine.

### components
Here you can find standalone components to use. Think of it as it would be integrated as a npm packet dependency.
These components will not depend on other parts of this app.
Components emit actions, but will never run business outside itself.

Components can have individual sections and partials.

### mixins
The mixins can be used everywhere, they provide logical parts related to their description.