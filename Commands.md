The bot prefix is `flex:`. Any of the following will work, as long as there is no space between the first command and the prefix.

## Commands

### `helpme`
Explains how food flex works to any user.

### `say <channel> <message>`
Allows you to send a message as the bot.

Channel Argument:
- main (food-chat)
- submissions 
- voting
- results

Message arugment can be any string enclosed in quote marks.

_Only the user with the `admin_id` in `data/config.json` can use this._

### `score`
Returns the scoreboard.

### `submissions`
Forces the submission period to start.

_Only the user with the `admin_id` in `data/config.json` can use this._

### `close_submissions`
Pauses submissions, and prevents users from posting into `#submissions`.

_Only the user with the `admin_id` in `data/config.json` can use this._
### `voting`
Forces the voting period to start.

_Only the user with the `admin_id` in `data/config.json` can use this._
### `results`
Forces the results period to start.

_Only the user with the `admin_id` in `data/config.json` can use this._

## Groups

There are 2 groups:
- `debug`
- `data`

### `debug` group
This group contains:

#### `force_status <period>` 
Allows you to change the bots presence and status to match the period. The arguments are:
- submissions
- voting
- results

_Only the user with the `admin_id` in `data/config.json` can use this._

#### `ping`
Just a simple ping pong test, to see if the bot is responding.

#### `test`
Just a simple test to see if the bot can message that channel, and the author individually.

### `data` group
This group contains:

#### `clear <list>`
Allows you to clear one of the lists.
Arguments:
- submissions
- voters
- votes

_Only the user with the `admin_id` in `data/config.json` can use this._

#### `force_json_dump <json_file>`
Save the data to the corresponding json file.
Arguments:
- data for daily data
- score for scoreboard

_Only the user with the `admin_id` in `data/config.json` can use this._

#### `get_data`
Returns the daily data dictionary.

#### `rude_quotes`
Returns all the quotes in the `rude` list found in `data/quotes.json`.

#### `winner`
Returns the user with the higest overall score.
