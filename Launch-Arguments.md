| name | usage example | description |
| ---- | ------------- | ----------- |
| game | --game=pump | Sets the gamemode. |
| theme | | |
| language | --language=es | Sets the game's language. |
| screen <br> *(SM-RIO only)* | `--screen=ScreenOptionsService` <br> `--screen` (to reset) | Sets the screen that will be shown during startup. This change is permanent, it must be reset using `--screen` without any args to wipe the test screen preference. |
| dopefish | --dopefish | Sets the bool `GAMESTATE->m_bDopefish` to `true`. The value can be obtained using `GAMESTATE:Dopefish()`. This value is never read in any theme or on the engine side, so you can repurpose it for whatever you want. |