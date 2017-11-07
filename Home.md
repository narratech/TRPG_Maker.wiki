Welcome to the TRPGMaker wiki!

TRPGMaker is an extension of [IsoUnity](https://github.com/Narratech/TRPGMaker/wiki/IsoUnity) to create tactical video-games.

The idea of creating a game with TRPGMaker is that many narrative/generic features can be done using IsoUnity (dialogues and also exploration of tile-based scenarios), but specific RPG features for tactic combat, estrategic character & inventory management, trading, crafting, role-playing dialogs, exploration special skills... The specific RPG features can be used independently, not necessarily implementing all modules in the same game.

Here you will learn what is the connection of this project with [IsoUnity](https://github.com/Victorma/IsoUnity) (and maybe other related projects such as [Puppeteer](https://github.com/Victorma/Puppeteer)).

1. IsoUnity creates maps with many cells, TRPGMaker uses a _selector_ to analyzing the cells around the layer character to paint the map with different color, thereby the player could know where he can move. The class where TRPGMaker and IsoUnity join is called _Painter_.

1. Game is used in IsoUnity to join a map with IsoUnity's tools, with TRPGMaker must include turn into Game to analyzing all the playable characters in the map.


Projects with similar names:
* TRPG Maker, board games design tool 
([BoardGameGeek](https://boardgamegeek.com/thread/1373459/game-design-tool-trpg-maker) and
[iTunes](https://itunes.apple.com/es/app/trpg-maker/id981990835?mt=12))


