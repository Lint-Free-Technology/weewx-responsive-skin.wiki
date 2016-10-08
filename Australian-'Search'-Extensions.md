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

Go to the BOM FTP Site <ftp://ftp.bom.gov.au/anon/gen/fwo> and find the XML file that corresponds to file ID that you require. For Parramatta the forecast information comes from both <ftp://ftp.bom.gov.au/anon/gen/fwo/IDN11060.xml> and <ftp://ftp.bom.gov.au/anon/gen/fwo/IDN10064.xml>.

You will need to inspect the files and see what information they provide. Once you are happy that you will use the files, they go in your _skin.conf_ file like shown below. The key you give defines how that file will be available in your skin template.

   ```
[AusSearch]
    ...   
    [[xml_files]]
        # Find your forecast at BOM
        # aussearch extension then makes XML available for cheetah
        NSWMETRO = ftp://ftp.bom.gov.au/anon/gen/fwo/IDN11060.xml
        SYDNEY = ftp://ftp.bom.gov.au/anon/gen/fwo/IDN10064.xml
```

In the above example, **$aus.NSWMETRO** and **$aus.SYDNEY** will be available as base tags in your skin templates.

From here, the XML wrapper portion of the search extension is providing mapping from XML to the forecast components required. Some examples are given below.

**XML File**
   ```
<?xml version="1.0" encoding="UTF-8"?>
    <amoc>
    ...
    <issue-time-local tz="EDT">2016-10-08T09:45:50+11:00</issue-time-local>
...
</amoc>
```

**Template Usage**
   ```
    <h6><small>
    #set $issueDateTime = $aus.NSWMETRO.amoc.issue__time__local.string
    Forecast for Parramatta<br/>
    Issued at $dateutil.parser.parse($issueDateTime).strftime("%I:%M%p") $aus.NSWMETRO.amoc.issue__time__local.tz on $dateutil.parser.parse($issueDateTime).strftime("%a %-d %b %Y")
    </small></h6>
```

**XML File**
   ```
?xml version="1.0" encoding="UTF-8"?>
    <forecast>
        <area type="location" description="Parramatta" aac="NSW_PT111" parent-aac="NSW_PW005">
            <forecast-period end-time-utc="2016-10-08T13:00:00Z" start-time-utc="2016-10-07T22:30:40Z" end-time-local="2016-10-09T00:00:00+11:00" start-time-local="2016-10-08T09:30:40+11:00" index="0">
                <element type="forecast_icon_code">17</element>
                <element type="air_temperature_maximum" units="Celsius">22</element>
                <text type="precis">Possible shower developing.</text>
                <text type="probability_of_precipitation">30%</text>
            </forecast-period>
```

**Template Usage**
   ```
...
#set $FC = $aus.NSWMETRO.forecast('area',description="Parramatta")
...
$FC.getNode('forecast-period',index=0).getNode('element',type="air_temperature_maximum")
...
```

The following is to be noted on the XML wrapper code
* * * *If the child item is individual then you should be able to access directly using the usual dot code format. The first example above shows this.
* * * *If the child item is one of multiple, then you will need to use *getNode* with the item name and a search. The second example above shows this.
* * * *If using dot code format, and the XML node/item has a dash '-' in the name, you will need to access via a double underscore '__'. 

The following is to be noted on the search extension code in relation to downloading the XML files
* * * *A default cache location of **/var/lib/weewx/aussearch** is used. YOu can adjust that in your skin.conf file.
* * * *The XML value of **next-routine-issue-time-local** under **amoc** is used to kick off downloading the next update of the forecast file after a staleness time to allow for a delay in the file being generated.
* * * *Adhoc updates of forecasts are sometimes provided by BOM. The code does not handle these at the moment as this would require constant checking of the file and not allowing the caching mechanism used.

For more examples look at the forecast code included in the **Responsive** skin.

##TODO
* * * *Allow for localisation away from **Sydney**. This includes the _Feels Like_, XML file cache code etc.
