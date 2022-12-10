#### Groups Resource (monday.groups)
- `get_groups_by_board([board_ids])` - Get all groups associated with a certain board or boards. Accepts a single id or a comma separated list of ids.

- `get_items_by_group(board_id, group_id)` - Get all items that are members of a given group.

- `create_group(board_id, group_name)` - Create a group on a given board.

- `duplicate_group(board_id, group_id)` - Duplicate a group and all its items on a given board.

- `archive_group(board_id, group_id)` - Archive a group on a given board.

- `delete_group(board_id, group_id)` - Delete a group on a given board.