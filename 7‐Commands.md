# Help Command
send `help command`
```
Syntax: help [category:str] [command:str]
Description: Show help messages
Usage:
 help command           - Command list
 help command <command> - Command info
 help console           - Console controls
```
# Console controls
```
Page up/Page down   - Scroll up/down
Up arrow/Down arrow - Previous/Next command
Tab/Right arrow     - Auto complete
Escape              - Cancel input
```
# Command list
```
help [category:str] [command:str] - Show help messages
stop - Stop server
restart - Restart server
logLevel <level:int> - Set log level
gs <mode:str> [name:str] [value:str] - Set/Toggle/List global state
update - Update server
list - List connected clients
disconnect <UID|ID> [reason:int] - Disconnect client
script <name:str> <uid:int> - Windy!!
createConfig [name:str] - Create new config with default values if it doesn't exist
deleteConfig [name:str] - Delete config if it exists
loadConfig [name:str] - Change current config
gpatch <mode:str> [gameDir:str] - Game patching tools
meta <mode:str> <input:str> <output:str> - Metadata patching tools
ua <mode:str> <input:str> [output:str] - UA patching tools
autopatch - Fetch autopatch data
ec2b <ver:str> <name:str> - Dump ec2b key
keygen - Attempt to generate key from packet dumps
register - Register account
pos [uid:int] - Print current position
scene <id:int> [uid:int] - Change scene
tp <x:int> <y:int> <z:int> [uid:int] - Teleport to location
coop [uid:int] - Change to coop world
monster <id:int> <lv:int> [uid:int] - Spawn monster
gadget <id:int> <lv:int> [uid:int] - Spawn gadget
vehicle [uid:int] - Spawn vehicle
killall [uid:int] - Kill all nearby monsters (32 Max)
ability <entityId:int> <uid:int> - Ability debug
god [uid:int] - Toggle god mode
heal [uid:int] - Heal all avatar in current team
recharge [uid:int] - Recharge all avatar in current team
guid [uid:int] - Show current avatar guid & equips guid
equip <guid:str> [uid:int] - Equip weapon or artifact
setcs <id:num> [uid:int] - Set candidate skill for current avatar
setfp <prop:str> <value:num> [uid:int] - Set fight prop for current avatar
talent <mode:str> [uid:int] - Edit/List current avatar talents
ar <level:int> [uid:int] - Set adventure rank
hcoin <amount:int> [uid:int] - Give primogem
mcoin <amount:int> [uid:int] - Give genesis crystal
scoin <amount:int> [uid:int] - Give mora
lightning <uid:int> - Spawn lightning at player continuously
material <id:int> [count:int] [uid:int] - Give material
weapon <id:int> [count:int] [uid:int] - Give weapon
artifact <id:int> [count:int] [uid:int] - Give artifact
artSet <id:int> [count:int] [uid:int] - Give artifact set
```