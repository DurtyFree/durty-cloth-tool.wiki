Testing your addon cloth resources **should always happen on a clean environment** - this means to not run any other mods or server resources other than what is needed to test your new clothes.

Depending on the type of your addon resource, this can be different.<br>
_Please keep in mind this article is WIP and will be enhanced further (With screenshots etc) in the future._

### Testing on alt:V
- Download and setup a clean alt:V server (https://altv.mp/#/downloads)
  - See the docs for more information regarding this: https://wiki.altv.mp/wiki/Tutorial:Setup_Windows_Server
- Download alt:V better clothing menu and put it in your server/resources folder (https://github.com/LeCyreaxYT/altv-better-clothing)
  - Make sure to add the resource name to the server.cfg file
- Move the by Durty Cloth Tool generated cloth addon resources to your server/resources folder
- Add `yourclothtoolresourcename` (Should be named like your cloth collection, visible in the build window) to your `server.cfg` as a seperate line below `resources: [` and before the enclosing `]`

Your server.cfg resources configuration could look similar to this:
```markdown
resources: [
  altv-better-clothing,
  newclothes
]
```
- Start your server and connect to it (localhost)
- Press `F6` to open the cloth menu and browse thru your new added clothes (They are always added to the end / last DLC clothes)

### Testing on FiveM
- Download and setup a clean FiveM server
  - See the docs for more information regarding this: https://docs.fivem.net/docs/server-manual/setting-up-a-server/
- Download vmenu and put it in your server/resources folder (https://forum.cfx.re/t/vmenu/88868)
  - Get latest release here: https://github.com/TomGrobbe/vMenu/releases
  - See detailed installation steps here: https://docs.vespura.com/vmenu/installation/#installation-steps
- Move the by Durty Cloth Tool generated cloth addon resources to your server/resources folder
- Add `start yourclothtoolresourcename` (Should be named like your cloth collection, visible in the build window) to your `server.cfg`
- Start your server and connect to it (localhost)
- Press `M` to open the menu and browse thru your new added clothes (They are always added to the end / last DLC clothes)

### Testing on Singleplayer
- Download and install OpenIV (https://openiv.com/)
- Open OpenIV ASI Manager and install ASI Loader & OpenIV.ASI
  - This allows for loading additional singleplayer mods without editing the original game
  - See the official tutorial by OpenIV regarding this: https://openiv.com/?p=1132
- There now should be a mods folder in your games directory, open this directory
- Move the by Durty Cloth Tool generated `dlc.rpf` file to this sub folder of your mods folder: `mods/update/x64/dlcpacks` (Create it if its not there)
- In order to make the game load this new dlc.rpf file, we need to modify the games dlclist.xml, this can be done by searching for dlclist.xml using OpenIV and copying it to your mods folder: `mods/update/update.rpf/common/data` (Create it if its not there)
- Edit the last entry of your dlclist.xml file and make sure to add a similar entry with the name of your addon cloth resource (Collection name your assigned when building the resource in Durty Cloth Tool)
- To apply the new clothes you will need some mod menu, suggested ones are:
  - Menyoo: https://github.com/MAFINS/MenyooSP/releases (5mods: https://gta5-mods.com/scripts/menyoo-pc-sp)
  - Character Menu: https://gta5-mods.com/scripts/charactermenu
  - (Please see related installation guides there)