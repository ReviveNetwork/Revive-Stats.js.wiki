# Welcome to the Revive-Stats.js wiki!
## Here are a list of functions the Stats API gives
## Games
BF2 and Bf2142
## Functions
[getPlayer](https://github.com/ReviveNetwork/Revive-Stats.js/wiki)
[getPlayers](https://github.com/ReviveNetwork/Revive-Stats.js/wiki)
[getLeaderboard](https://github.com/ReviveNetwork/Revive-Stats.js/wiki)
## Usage
```JS
const stats = require('revive-stats.js');
stats.bf2.getPlayers("Melroy").then(console.log)//returns an array of player objects
```