The Weewx Responsive skin has some additional 'search' extensions to allow for display Australia 'Feels Like' description as well as display of BOM forecast information.

###Usage

Copy [aussearch.py](https://github.com/dcapslock/weewx-responsive-skin/blob/master/Aus/aussearch.py) to your weewx _user_ folder. See [Custom code and extensions](http://www.weewx.com/docs/usersguide.htm#Custom_code_or_extensions) in the weewx users guide.

Once _aussearch.py_ is part of your weewx installation, your skins will be able to reference the _$aus_ search tag.

###Feels Like

The _Feels Like_ extension allows for translating the apparent temperature into a description. From weewx version 3.5 onwards, the observation **appTemp** is calculated from **temperature**, **humidity** and **wind**.

_Feels Like_ text is derived from the Australian Bureau of Meteorology (BOM) standard text. See [BOM Weather Words](bom.gov.au/info/wwords) and select the **Temperature** tab. **NOTE**: The current implementation is only for **Sydney** using apparent temperature values for **Coast and ranges south of tropics** or **South of 33° S plus ranges**. Contributions to improve code welcome.

You can get the _Feels Like_ text for an apparent temperature using the **appTemp** as follows

   ```
$aus.feelslike($day.appTemp.max.raw, $day.appTemp.maxtime.raw)
```

The _feelslike_ search function takes in the apparent temperature, and the time of day for that temperature. the above code is for the _Feels Like_ text for the maximum apparent temperature or the day.

