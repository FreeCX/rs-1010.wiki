Game use ini config file placed in `./resources/config.ini`\
All default values you can find in `src/consts.rs`.

Let's walk through supported sections.

## `score` or __Leaderboard section__
This section contains only three keys (`users`, `scores` and `times`). All values is separated by `,` character and have same length.

#### Keys
- `users` — list of user names (__Vec\<String\>__; default: __[]__)
- `scores` — list of user scores (__Vec\<u32\>__; default: __[]__)
- `times` — list of user played time in format: (__Vec\<String\>__; default: __[]__; format: `hour:minutes:seconds`)

### Example
```ini
[score]
users = user1,user2,user3
scores = 9000,8780,8300
times = 00:09:10,00:11:30,00:05:42
```

## `game` or __Gameplay configuration section__

#### Keys
- `show_highscore_at_start` — (__true__|__false__; default: __false__)
- `magnetization` — figure in "hand" attract to game field (__true__|__false__; default: __false__)
- `blend` — figure in "hand" blend with game field (__true__|__false__; default: __true__)
- `alpha` — blend factor (__[0, 255]__; default: __150__)
- `fps` — game fps (default: __60__)
- `username` — default username (_used with_ __ask\_username__; default: __user__)
- `ask_username` — need to ask username to add in leaderboard or take name from previous param (__true__|__false__; default: __true__)
- `state` — current game state (__[a-zA-Z0-9+~]{36}__; for details see `src/save.rs`)

### Example
```ini
[game]
show_highscore_at_start = false
magnetization = false
blend = true
alpha = 150
fps = 60
username = user
ask_username = true
state = abMGcdHkh4abKK2abWBaaaaq4aaaaaaaaanG
```

## `audio` or __Game audio section__
#### Keys
- `enable_sound` — on|off sound effects (__true__|__false__; default: __true__)
- `enable_music` — on|off background music (__true__|__false__; default: __true__)
- `volume_sound` — sound effects volume (__[0, 128]__; default: __20__)
- `volume_music` — background music volume (__[0, 128]__; default: __128__)

### Example
```ini
[audio]
enable_sound = true
enable_music = true
volume_sound = 20
volume_music = 128
```

## `color` or __Game palette section__
All value present by three values aka `R`, `G`, `B`

#### Keys
- `game_background` — background color (default: __100, 100, 100__)
- `field_background` — game field color (default: __170, 170, 170__)
- `font` — main font color (default: __200, 200, 200__)
- `light` — second font color (default: __255, 255, 255__)
- `border` — border color of game menus (default: __210, 210, 210__)
- `fig<N>` — color of _Nth_-figure (default: `see example`)

### Example
```ini
[color]
game_background = 100, 100, 100
field_background = 170, 170, 170
font = 200, 200, 200
light = 255, 255, 255
border = 210, 210, 210
fig1 = 230, 100, 100
fig2 = 230, 210, 100
fig3 = 100, 230, 100
fig4 = 230, 100, 200
fig5 = 100, 230, 200
fig6 = 100, 200, 230
fig7 = 100, 100, 230
fig8 = 210, 100, 230
```