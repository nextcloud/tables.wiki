Here's some stuff good to know as an developer for this app.

# Frontend

## VUE - Folders and their usage

### src

#### shared
*Some components could be useful over the whole project. They don't have any dependencies.*

   **components**
    *This components could also be in the NcVue library.*

    ncTable
    - NcTable 
    - partials
        - TableHeader
        - TableRow
        - TableCell* {Html, Progress, Stars, ...} [RENDER TABLE CELL]

    ncBox | NcCard
    - NcBox


    **mixins**
    *Generic mixins, could be injected where needed.*
    - Formatting
    - TablePermissions?

    **modals**
    *Generic modals, will be loaded everywhere.*
    - DialogConfirmation

    **API**
    *API library to inject where needed.*
    - Share
    - Table
    - ...

#### modules
*These are business scopes that handle their business. Communication via eventBus.*

    **navigation**
    - Navigation
    - sections
        - TableList
        - Filter
        - Modals
    - partials
        - NavigationTableItem

    **main**
    - TableContent
    - sections
        - OptionsBar
        - TableViewMode -> use NcTable
        - BoxViewMode -> use NcBox
        - BlogViewMode
        - Modals [newRow -> FORM FOR TABLE CELL]
    - partials
        - BlogItem

    **sidebar**
    - Sidebar
    - sections
        - Sharing

    **charts**
    .. maybe one day


#### pages
*Pages are the layout for the main content part.*
- DefaultContentView
- Startpage



#### Store
- store {activeTableId, ...}
  - tables
  - rows
  - viewConfig

Manage:
- tables list
- active table ID
- rows for active table (view)
- view config


#### EventBus

Events:
- addedNewShare


#### General consideration
* Every store has its own loading state.