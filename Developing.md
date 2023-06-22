Here's some stuff good to know as an developer for this app.

# General

## Setup

### GitHub Codespaces / VS Code devcontainer
*This was added with version 0.5.1.*

- Open code spaces or the repository in VS Code to start the dev container
- The container will automatically install all dependencies and build the app
- Nextcloud will be installed from the master development branch and be available on a port exposed by the container


## Column types
The tables can define their own structure by adding columns. A column is a class with the superclass AbstractColumn. This superclass unifies common attributes such as tableID, title, etc. There are further AbstractColumn types that group multiple column types with similar content. They currently are:  
* `AbstractNumberColumn`
* `AbstractDatetimeColumn`
* `AbstractTextColumn`
* `AbstractSelectionColumn`

Finally, the single column classes extend directly the AbstractColumn (currently none) or one abstract subclass of it. They implement the logic that differs between the single column types like `sort`, `isSearchStringFound`, `isFilterFound` and more. Also the column type, which is stored as an attribute, is set in them. It is formatted as snake_case with dashes:
E.g.
* `number` for NumberColumn
* `text-long` for TextLongColumn
* ...

Following column-types are known:
* `TextLine`
* `TextLong` deprecated since v0.5.0 and NC >= 26
* `TextRich` new since v0.5.0 and NC26
* `TextLink`
* `Number`
* `NumberStars`
* `NumberProgress`
* `Selection`
* `SelectionMulti`
* `SelectionCheck`
* `Datetime`
* `DatetimeDate`
* `DatetimeTime`

You can fetch all served column-types from the capabilities (since v0.5.0):
`curl http://admin:admin@nextcloud.local/ocs/v1.php/cloud/capabilities\?format\=json -H 'OCS-APIRequest: true' | jq .ocs.data.capabilities.tables.column_types`

### How to create or adjust a (new) column type
#### Frontend
To create a new column type the following steps have to be done
1. Add an enum value in the ColumnTypes
    1. In file `src/shared/components/ncTable/mixins/columnHandler.js` add an entry <YourColumnType>: '<your-column-type>'
2. Create a new class for you column type (for help compare to an existing column class)
    1. In `src/shared/components/ncTable/mixins/columnsTypes/` create a new file with the name of your column type in camelCase.
    2. In this file create a class for your column type that extends either from the AbstractColumn or any abstract subclass of it.
    3. The constructor gets the data of the colum. Pass the data to the super constructor and set the type attribute to the in 1. created ColumnType.
    4. Implement all relevant methods. In particular methods `sort`, `isSearchStringFound`, `isFilterFound` are likely to have to be implemented.
3. Create a form for your column type to be able to create and edit it.
    1. In `src/shared/components/ncTable/partials/columnTypePartials/forms/` create and implement a new .vue file to fill the relevant informtion for your column type
    2. In `src/shared/components/ncTable/partials/columnTypePartials/tableDisplay/` create and implement a .vue file to show the current information about your column type when editing the columns
    * Compare to forms of other column types for help
3. Edit `src/modules/main/modals/CreateColumns.vue` to be able to open your form
    1. Import your form and add it to `components`
    2. In `src/modules/main/partials/ColumnTypeSelection.vue` add your column type to the `typeOptions` and adjust the template
    3. Add a div in `src/modules/main/modals/` that shows your form when your column type is selected
4. Edit `src/modules/main/modals/EditColumns.vue` to be able to edit the column of your column type
    1. Import and add your tableDisplay component and the form component to be displayed conditionally. 
5. In `src/modules/main/partials/ColumnFormComponent.vue` import and add your form to the components
6. In `tables/src/shared/components/ncTable/mixins/columnParser.js` import your column class and add your case in the switch
7. In `src/shared/components/ncTable/mixins/filter.js` add your ColumnType to all filters that should be compatible with it
8. In `src/shared/components/ncTable/partials/` create a `TableCell<YourColumnType>.vue` file to adjust how the table cell content is displayed in the table
    * Compare to files of other column types for help
9. Import the newly created `TableCell<YourColumnType>.vue` to `src/shared/components/ncTable/partials/TableRow.vue` and add your case to the switch


## Formats

### Date & time
The tables app uses a default internal format to store data. This look like the following (related to the php DateTime class):
* Date `Y-m-d` _example '2023-12-24'_
* Time `H:i` _example '09:00'_
* Datetime `Y-m-d H:i` _example '2023-12-24 12:00'_

You should use this format. For imports and we also support iso date string _(example 2019-09-07T15:50:00+01:00)_.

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