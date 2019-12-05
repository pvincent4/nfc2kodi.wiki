## API

http://kodi.wiki/view/JSON-RPC_API/v6
http://forum.kodi.tv/showthread.php?tid=157996
http://kodi.wiki/view/JSON-RPC_API/Examples

Built in Functions
http://kodi.wiki/view/List_of_built-in_functions
https://codedocs.xyz/xbmc/xbmc/

### song structure
https://kodi.wiki/view/JSON-RPC_API/v9#List.Fields.All

### examples
curl --header 'Content-Type: application/json' --data "{\"jsonrpc\":\"2.0\",\"id\":\"1\",\"method\": \"AudioLibrary.GetSongs\", \"params\": { \"limits\": {\"start\":0, \"end\":15},\"properties\": [ \"albumid\" ],\"filter\": { \"artist\": \"Serge Gainsbourg\" } }, \"id\": \"libSongs\"}" http://osmc.local/jsonrpc

curl --header 'Content-Type: application/json' --data "{\"jsonrpc\":\"2.0\",\"id\":\"1\",\"method\": \"Player.Open\", \"params\": { \"item\":{\"file\":\"plugin://plugin.video.youtube/play/%3Fvideo_id%3DLL4PasDd25MXqlXBogBw9CAg\"}}}" http://osmc.local/jsonrpc

curl --header 'Content-Type: application/json' --data "{\"jsonrpc\":\"2.0\",\"id\":\"1\",\"method\": \"Playlist.Insert\", \"params\": [1,1,{\"file\":\"plugin://plugin.video.youtube/play/?playlist_id=LL4PasDd25MXqlXBogBw9CAg\"}]}" http://osmc.local/jsonrpc

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","method":"Application.SetMute","params":{"mute":"toggle"},"id":1}

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","id":"1","method":"Player.Open","params":{"item":{"file":"smb://freebox/disque%20dur/Musiques/0-Kids/Chanter%20en%20voiture/01.%20En%20route.ogg"}}}

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","id":"1","method":"Player.Open","params":{"item":{"directory":"smb://freebox/disque%20dur/Musiques/0-Kids/"},"options":{"repeat":"all","shuffled":true}}}

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","id":"1","method":"Player.Open","params":{"item":{"file":"plugin://plugin.audio.radio_de/station/4234"}}}

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","id":"1","method":"Player.Open","params":{"item":{"directory":"smb://freebox/disque%20dur/Musiques/"},"options":{"shuffled":true}}}

http://osmc.local/jsonrpc?request={"jsonrpc":"2.0","id":"1","method":"Player.Open","params":{"item":{"file":"plugin://plugin.video.youtube/play/?playlist_id=PLFfUVs7JWNx-S4iZYPZnk2mc7-huhWa7e"}}

http://osmc.local/jsonrpc?request={%22jsonrpc%22:%222.0%22,%22id%22:%221%22,%22method%22:%22GUI.ActivateWindow%22,%22params%22:{%22window%22:%22visualisation%22}}

case 'mute2':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"Application.SetMute","params":{"mute":"toggle"},"id":1}'); 
 break;

case 'next':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"Player.GoTo","params":{"playerid":1,"to":"next"},"id":1}'); 
break;

case 'mute':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"Player.PlayPause","params":{"playerid":1,"play":"toggle"},"id":1}'); 
break;

case 'vol_moins':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"Application.SetVolume","params":{"volume":10},"id":1}'); 
break;  

case 'vol_plus':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"Application.SetVolume","params":{"volume":70},"id":1}'); 
break;

case 'reboot':
httpGet('../jsonrpc?request={"jsonrpc":"2.0","method":"System.Reboot","id":1}'); 
break;

"jsonrpc":"2.0","id":1,"method":"Player.Open","params":{"item":{"playlistid":1},"options":{"repeat":"all"}}

***

### CONF
sftp://osmc@osmc.local/home/osmc/.kodi/userdata/favourites.xml
sftp://osmc@osmc.local/home/osmc/.kodi/userdata/sources.xml

root 404 0.0 0.0 1508 420 ? Ss 01:05 0:00 /bin/sh /etc/init.d/nfc2http start
root 407 0.0 0.3 5728 2436 ? S 01:05 0:00 sudo /home/osmc/0-nfc2http/nfc2http
root 424 3.6 1.0 24112 8096 ? S 01:05 0:03 /home/osmc/0-nfc2http/nfc2http

.kodi/userdata/autoexec.py
Démarrage : http://kodi.wiki/view/Autoexec.py

import xbmc
xbmc.executebuiltin('XBMC.PlayMedia(plugin://plugin.audio.radio_de/station/4234)')

http://kodi.wiki/view/List_of_built-in_functions

***

## EXT CONTROLS
## Lirc
userdata
LircMap.xml
keymap/Remote.xml

<remotedelay>10</remotedelay>
<remoterepeat>800</remoterepeat>

## Bridging Google Home KODI
https://github.com/bwssytems/ha-bridge/wiki/Kodi-volume-control
https://www.jeedom.com/forum/viewtopic.php?t=30076

***

##Web Interface 

Chorus
https://github.com/jez500/chorus2
sftp://osmc@osmc.local/usr/share/kodi/addons/webinterface.default

Smart Playsists : http://webcache.googleusercontent.com/search?q=cache:u4XAB4PxVzgJ:kodi.wiki/view/smart_playlists+&cd=1&hl=fr&ct=clnk&gl=fr&client=ubuntu

##SKINS
http://kodi.wiki/view/Skinning_Manual
http://kodi.wiki/view/Animating_Your_Skin
/home/pvincent/Programmation/Raspberry/Kodi/addons/screensaver.picture.slideshow/resources/skins/default/720p
***

## CONTENTS

RSS MIX
http://www.rssmix.com/?mix_id=8238308


CHANGE SKINS BEHAVIOUR
Picture slideshow : /home/pvincent/Programmation/Raspberry/Kodi/addons/screensaver.picture.slideshow/resources/skins/default/720p

## WEB
sftp://osmc@osmc.local/usr/share/kodi/addons/webinterface.default

### GALLERY MOBILE
https://graygrids.com/item/elevator-metro-ui-inspired-responsive-bootstrap-template/
https://github.com/jtherczeg/elevator-theme
https://github.com/IronSummitMedia/startbootstrap-thumbnail-gallery

DVPT
Json to Jquery : http://www.mkyong.com/jquery/jquery-loop-over-json-string-each-example/

***

##MISC
##Fonctions linéaires affines
https://www.editions-petiteelisabeth.fr/calculs_fonctions_affines_1.php

##Sorting methods
https://codedocs.xyz/AlwinEsch/kodi/group___list__of__sort__methods.html
https://forum.kodi.tv/showthread.php?tid=167987&pid=1454037#pid1454037

TV https://repo.cecchettosylvain.fr/zip/

https://www.plex.tv/your-media/

##Bluetooth
* https://discourse.osmc.tv/t/testing-bluetooth-audio-streaming-a2dp/9116
*BLUETOOTH
https://discourse.osmc.tv/t/stream-audio-from-osmc-kodi-to-bluetooth-audio-device/7707

sudo apt-get install bluez pulseaudio pulseaudio-module-bluetooth

https://discourse.osmc.tv/t/testing-bluetooth-audio-streaming-a2dp/9116

http://kodi.wiki/view/PulseAudio#Combined_Output_aka_dual_audio
