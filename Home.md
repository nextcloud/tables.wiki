Here you can find documentations about the
# Nextcloud app &raquo;tables&laquo;

With this app you are able to create your own tables with individual columns. You can start with a template or from scratch and add your wanted columns.

## Features
- Create and edit tables, from scratch or template
- Create and manage columns
- Create and manage rows (lines in your table)
- Search, filter and sort tables
- Export data as csv
- Import data from common table formats
- Share tables with users and groups, control permissions for each sharing
- Get notified about changes to rows and columns, and when you are assigned ([Notifications](Notifications))
- ... ([Roadmap](https://github.com/orgs/nextcloud/projects/74/views/1))

### Available column types
* Textline or rich text
* Link
* Number
* Progress bar
* Stars rating
* Yes / No tick
* Date and/or time
* Multi selection and single selection
* ... ([linked discussion](https://github.com/datenangebot/tables/discussions/20))

## Known limitations

Opening a table loads all of its rows at once. The practical limit is the number of cells (rows × columns): with PHP `memory_limit = 512M` it is about **390,000 cells** (measured on Tables 2.5.0), for example ~38,000 rows with 10 columns. Large tables get slow well before that, and imports, deletes and widely shared tables have their own costs.

Details, thresholds and what admins can do today: [Limitations](Limitations).

## Security
If you have any hints about securing this app, you are very welcome.

### Vulnerability
Report any potential security bug to us via [our HackerOne page](https://hackerone.com/nextcloud) following our [security policy](https://nextcloud.com/security/) instead of filing an issue in our bug tracker.

## License
This app goes under the GNU Affero General Public License v3.0.

Please make sure to match the license within your project.

### Third party
* [phpspreadsheet](https://github.com/PHPOffice/PhpSpreadsheet) -> MIT license
* [tiptap markdown editor](https://tiptap.dev/) -> MIT license
