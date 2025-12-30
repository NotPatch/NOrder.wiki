# NOrder — PlaceholderAPI Expansion

Placeholders

Global
- `%norder_orders_total%` — Returns the total number of orders in the system.

Order fields (`%norder_order_<orderId>_<field>%`)
- `%norder_order_<orderId>_material%` — Item material name (e.g. `DIAMOND`).
- `%norder_order_<orderId>_amount%` — Quantity requested by the order.
- `%norder_order_<orderId>_price%` — Order price.
- `%norder_order_<orderId>_buyer%` — Creator/buyer player name.
- `%norder_order_<orderId>_status%` — Order status (e.g. `ACTIVE`, `COMPLETED`).
- `%norder_order_<orderId>_createDate%` — Order creation date (plugin date format).
- `%norder_order_<orderId>_expirationDate%` — Order expiration date (plugin date format).

Player stats (contextual: `%norder_player_<type>%` — uses placeholder player)
- `%norder_player_totalOrders%` — Total orders placed by the player (stored statistics).
- `%norder_player_totalEarnings%` — Total earnings recorded for the player (stored statistics).
- `%norder_player_totalDelivered%` — Total items delivered by the player (stored statistics).
- `%norder_player_totalCollected%` — Total items collected by the player (stored statistics).
- `%norder_player_currentOrder%` — Number of current orders associated with the player's UUID.
- `%norder_player_activeOrder%` — Count of the player's orders with status `ACTIVE`.
- `%norder_player_availableleftOrder%` — Remaining order slots (requires player online; offline -> `0`).
- `%norder_player_limitOrder%` — Player's order limit (requires player online; offline -> `1`).

Player stats by name (`%norder_player_<player_name>_<type>%`)
- Same types as above but for the specified player name. Player name is reconstructed from all parts between the first and last underscore, so underscores in names are supported.
- Examples:
  - `%norder_player_NotPatch_totalOrders%`
  - `%norder_player_Player_With_Underscores_totalEarnings%`

Edge cases
- Missing order id -> placeholder returns empty string (`""`).
- Missing player statistics -> returns `"0"`.
- `availableleftOrder` and `limitOrder` require the target player to be online (otherwise `0` or `1` respectively).
- Date fields use the plugin's configured date format (`Settings.DATE_FORMAT`).
