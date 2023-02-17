# Requirements
## Database
Your database have to support native json datatype.

# OCC
## List tables
Return a list of tables as _json_. You can set a _userId_ to filter for that user. Additionally set `--no-shares`, if you just want to get the tables that are owned by that user.

`occ tables:list [-c|--count] [--no-shares] [<user-id>]`