### What can I do with this Helper Class?
Well, This is a WIP class so right now it only supports basic profile queries and formatting functions. At some point I plan to add many more things such as bulk queries with pagination, Storing methods and many many more!

Alright, Back to business. To start I will list some use cases it can do right now.
***
##### getPlayerInfo(String $id): Array
```php
$data = $SteamUser->getPlayerInfo('76561198125156253');
print_r($data);
```
Returns:
```
Array
(
    [steamid] => 123456789
    [communityvisibilitystate] => 3
    [profilestate] => 1
    [personaname] => Example Name
    [profileurl] => "https://steamcommunity.com/id/example/" // The profiles custom URL
    [avatar] => "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/0e/0e6aa9805763140ad11f583270f86b355bab34be.jpg"
    [avatarmedium] => "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/0e/0e6aa9805763140ad11f583270f86b355bab34be_medium.jpg"
    [avatarfull] => "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/0e/0e6aa9805763140ad11f583270f86b355bab34be_full.jpg"
    [avatarhash] => 0e6aa9805763140ad11f583270f86b355bab34be
    [lastlogoff] => 1593500000
    [personastate] => 1
    [realname] => example
    [primaryclanid] => 103582791439527982
    [timecreated] => 1391378336
    [personastateflags] => 0
    [loccountrycode] => CA
    [locstatecode] => ON
)
```
***
###### Small Note:
> These next few functions can take any steamid and convert it to the new format requested. 
***
##### getCommunityID(String $id): Int
```php
$data = $SteamUser->getCommunityID('76561198125156253');
echo $data;
```
Returns:
```
76561198125156253
```
***
##### getSteamID(String $id): String
```php
$data = $SteamUser->getSteamID('76561198125156253');
echo $data;
```
Returns:
```
STEAM_0:1:82445262
```
***
##### getUserID(String $id): String
```php
$data = $SteamUser->getUserID('76561198125156253');
echo $data;
```
Returns:
```
164890525
```
### Currently that is all that is supported, More to come soon.