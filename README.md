# NSMBUD PSVita Port

**YOU NEED TO BUY YOUR OWN COPY AND DUMP IT**

> [!CAUTION]
> This project IS vibecoded. ALSO ANY ISSUES THAT YOU HAVE WITH IT THAT COMES FROM YOU RUNNING THE GAME WITHOUT GAMEOS WILL BE CLOSED, THIS **NEEDS** GAMEOS.

## How to apply the patch

- Go to the Release page and download the main zip (main.zip) and extract it.
- Install the vpk that's inside and extract the ``hos32vita`` folder to ``ux0:data``
- Download the patcher from the release page.
- Extract it.
- Dump your own copy of the game's ``romfs`` folder and place it next to ``ApplyPatch.bat`` (so you have ``ApplyPatch.bat`` and ``romfs\`` side by side).
- Run ``ApplyPatch.bat`` and wait.
- Let it finish; the patched game data will be in ``out\romfs``.
- Open VitaShell, connect your PS Vita to your PC and copy the ``out\romfs`` folder over to ``ux0:data/hos32vita/0100EA80032EA000``.

Report any bugs report in Issues!

## Credits

- cy (me!) - Port & Intro anim
- kupiddo - Idea (Ily bro bro)
- AJ170 - Manual
