# BeamNG.Earth French Scenery Large Expansion

[**Download the Windows ZIP**](https://github.com/wyo-backroads/Beamng.Earth-French-Scenery-Large-Expansion/releases/download/v1.0.1/BeamNG.Earth-French-Scenery-Large-Expansion-1.0.1.zip) · [Release page](https://github.com/wyo-backroads/Beamng.Earth-French-Scenery-Large-Expansion/releases/tag/v1.0.1)

The **1.0.1 Hot Fix** for French Scenery Large Expansion runs on **BeamNG.Earth 1.10.1-beta**. It expands French road signs, destination boards, roadside props, and regional buildings across metropolitan France, including Corsica.

## Changes in 1.0.1 Hot Fix

- **Automatic road-tile recovery.** When a scenery batch fails, the server can finish the tile with its road geometry and collision, then retry the missing scenery in the background. This includes the road-loading fixes for La Tour-du-Pin and Marseille.
- **Correct apostrophes on road signs.** The A16 service-area board at Marck now reads **Aire d’Offekerque**. The same fix applies to other generated sign names.

## Launch on Windows

1. Close BeamNG.drive and any running BeamNG.Earth launcher or server.
2. Download the Windows ZIP above, choose **Extract All**, and open the extracted folder containing `tester_france.bat`.
3. Double-click `tester_france.bat` and follow the on-screen prompts. If asked, select your active BeamNG.drive user folder and confirm that you want to replace the installed BeamNG.Earth mod.
4. When the server is ready, leave its window open. Start BeamNG.drive and choose **Freeroam → BeamNG.Earth**.

If setup reports that Python is missing, install Python 3.10 or later with **Add Python to PATH** selected, then run the batch file again. [Download Python](https://www.python.org/downloads/)

## Switching between the French and official launchers

Both launchers use the same installed BeamNG.Earth mod when they point to the same BeamNG.drive user folder.

- **French Scenery launcher (`tester_france.bat`)** uses the server and mod bundled in this ZIP and starts the server with the French scenery settings enabled. It installs the French build and replaces your current BeamNG.Earth mod in the game.
- **Official TecnaGamer launcher** uses its own server and mod. On a normal launch, it automatically replaces the installed French mod with the official build, even if both show the same version number. The official launcher separately offers updates from TecnaGamer’s release channel.

To restore the French scenery, close the game and official launcher, then run `tester_france.bat` again from the extracted French folder. Keep that folder so you can switch back.

[French build source](https://github.com/wyo-backroads/BeamNG.Earth/tree/85923000af705789452a1d46683242e748692c4c) · [Official BeamNG.Earth 1.10.1-beta](https://github.com/TecnaGamer/BeamNG.Earth/releases/tag/v1.10.1-beta)
