The Weewx Responsive skin has some additional 'search' extensions to allow for display Australia 'Feels Like' description as well as display of BOM forecast information.

###Usage

Copy [aussearch.py](https://github.com/dcapslock/weewx-responsive-skin/blob/master/Aus/aussearch.py) to your weewx _user_ folder. See [Custom code and extensions](http://www.weewx.com/docs/usersguide.htm#Custom_code_or_extensions) in the weewx users guide.

Once _aussearch.py_ is part of your weewx installation, your skins will be able to reference the _$aus_ search tag.

##Feels Like

The _Feels Like_ extension allows for translating the apparent temperature into a description. From weewx version 3.5 onwards, the observation **appTemp** is calculated from **temperature**, **humidity** and **wind**.

_Feels Like_ text is derived from the Australian Bureau of Meteorology (BOM) standard text. See [BOM Weather Words](bom.gov.au/info/wwords) and select the **Temperature** tab. **NOTE**: The current implementation is only for **Sydney** using apparent temperature values for **Coast and ranges south of tropics** or **South of 33° S plus ranges**. Contributions to improve code welcome.

You can get the _Feels Like_ text for an apparent temperature using the **appTemp** as follows

   ```
$aus.feelslike($day.appTemp.max.raw, $day.appTemp.maxtime.raw)
```

The _feelslike_ search function takes in the apparent temperature, and the time of day for that temperature. the above code is for the _Feels Like_ text for the maximum apparent temperature or the day.

##Forecast

The forecast part of the 'search' extensions is a simple wrapper of the BOM forecast XML files. At the current time the implementation has been enough to support forecast information for **Parramatta** in an attempt to mimic the BOM forecast page for **Parramatta**. If you need to implement forecast for another area, some trial and error may need to take place. Adjusting for another area in Sydney should be straightforward with just inspection the forecast XML files described below and changing the required area. If you need to get forecast information for another area of Australia, then you may need to search through the BOM XML files for the correct file. Some guidance is given below, but this may not be extensive.

###Forecast File

You will need to find the forecast XML file for your area. The best way to do this is to go to the forecast page for your area and find the **Product derived from** statement. For **Parramatta** the forecast page is <http://www.bom.gov.au/nsw/forecasts/parramatta.shtml> where you will fine **Product derived from IDN11060 and IDN10064**

Go to the BOM FTP Site <ftp://ftp.bom.gov.au/anon/gen/fwo>
