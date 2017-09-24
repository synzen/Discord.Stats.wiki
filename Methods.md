Methods are what I call the different types of information that gets represented.

## "Current"
Methods that provide current data. Placeholder name because I can't think of anything else.

#### game
Count members currently playing a game, organized by the most played game. Bot members are excluded.

|Params|Value|Default|Description|
|---|---|---|---|
|full| | |Account for members not playing a game.|

#### roles
Count members that has at least one custom role, organized it by the most used role. Bot members are excluded.

## "Trackers"

Methods that track data over time.

#### totalUsers

Total number of members.

|Params|Value|Default|Description|
|---|---|---|---|
|maxplots|Number|`30`|Only use the `maxplots` most recent data plots.|
|excel|||Export as an excel workbook, with two spreadsheets labeled "Chart" and "Table".|


#### onlineUsers

Number of online members.

|Params|Value|Default|Description|
|---|---|---|---|
|full| | |Combine with a totalUsers plot.|
|maxplots|Number|`30`|Only use the `maxplots` most recent data plots.|
|excel|||Export as an excel workbook, with two spreadsheets labeled "Chart" and "Table".|

#### messageMinimum

Number of members who have posted at least X number of messages.

|Params|Value|Default|Description|
|---|---|---|---|
|maxplots|Number|`30`|Only use the `maxplots` most recent data plots.|
|excel|||Export as an excel workbook, with two spreadsheets labeled "Chart" and "Table".|

#### totalMessages

Total number of messages sent.

|Params|Value|Default|Description|
|---|---|---|---|
|maxplots|Number|`30`|Only use the `maxplots` most recent data plots.|
|excel|||Export as an excel workbook, with two spreadsheets labeled "Chart" and "Table".|