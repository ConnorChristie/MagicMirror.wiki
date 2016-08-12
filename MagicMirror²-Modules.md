##Default modules:
The following modules are installed by default.
- [**Clock**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/clock)
- [**Calendar**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/calendar)
- [**Current Weather**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/currentweather)
- [**Weather Forecast**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/weatherforecast)
- [**News Feed**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/newsfeed)
- [**Compliments**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/compliments)
- [**Hello World**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/helloworld)
- [**Alert**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/alert)

##Optional Modules:
##Installing:
To install 3rd party or your own custom modules just follow these steps:
- Navigate to the modules folder via the follow command: `cd ~/MagicMirror/modules`.
- Clone the module from github: `git clone https://github.com/author/module-name` (remembering to replace the URL with that of the module on github).
- Follow any additional instruction on from the modules readme.
- Add your brand new module to your config! This is the file `config/config.js` that you duplicated earlier. Edit this in your favourite editor and add:
    
    ```
    {
        module: 'module name',
        position: 'position',
        header: 'optional header',
        config: {
            extra option: 'value'
        }
    },
    ```
    to the list of modules. You can look at the default modules for examples and further details can be found on the main readme.

##3rd party modules:
The following modules are created by their respective authors:

- **[wuforecast by MattLugar](https://github.com/MattLugar/wuforecast)** <br> Weather Underground Forecast Module Retrieves forecast from Weather Underground. Also adds a percentage probability of precipitation to forecast display.

- **[MMM-FRITZ-Box-Callmonitor by PaViRo](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor)** <br> FRITZ!Box Callmonitor (Display an alert when someone is calling and offers a call history...)

- **[MMM-Callmonitor-Current-Call by PaViRo](https://github.com/paviro/MMM-Callmonitor-Current-Call)** <br> Extension for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor) (Displays the currently active call)

- **[MMM-Facial-Recognition by PaViRo](https://github.com/paviro/MMM-Facial-Recognition)** <br> Facial recognition and module swapping based on the current user ...

- **[MMM-Wunderlist by PaViRo](https://github.com/paviro/MMM-Wunderlist)** <br> Displays your Wunderlist todos on your mirror ...
 
- **[MMM-wordnik by Vendittelli](https://github.com/SVendittelli/MMM-wordnik)** <br> Get the word of the day, its definition, and origin ...

- **[MMM-SystemTemperature by MichMich](https://github.com/MichMich/mmm-systemtemperature)** <br> Display your Raspberry Pi's processor temperature on your MagicMirror.

- **[MMM-Netatmo by CFenner](https://github.com/CFenner/MagicMirror-Netatmo-Module)** <br> Display your Netatmo in/outdoor weather station data on your MagicMirror.

- **[MMM-Sonos by CFenner](https://github.com/CFenner/MagicMirror-Sonos-Module)** <br> Display the currently playing track of your Sonos system.

- **[MMM-AirQuality by CFenner](https://github.com/CFenner/MagicMirror-AirQuality-Module)** <br> Display the air quality index a for a certain location.

- **[MMM-Traffic by SamLewis0602](https://github.com/SamLewis0602/MMM-Traffic)** <br> Display commute travel time with current traffic conditions factored in. Can be used for driving, biking, walking, and public transit.

- **[MMM-iCloud-Client by Bitte-ein-Bit](https://github.com/bitte-ein-bit/MMM-iCloud-Client)** <br> Load iCloud addressbook and provide birthday iCal feed for calendar module and addressbook for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor).

- **[MMM-LocalTransport by CFenner](https://github.com/CFenner/MagicMirror-LocalTransport-Module)** <br> Display the next public transport connections for a certain route.

- **[MMM-Ping by CFenner](https://github.com/CFenner/MagicMirror-Ping-Module)** <br> Display the mirrors connection status.

- **[MMM-Windfinder by CFenner](https://github.com/CFenner/MagicMirror-Windfinder-Module)** <br> Display the wind forecast for a location, important for surfers & sailors.

- **[MMM-Scrobbler by PtrBld](https://github.com/PtrBld/MMM-Scrobbler)** <br> Display the current playing song from Spotify, ITunes and Co.

- **[Snow by nhubbard](https://github.com/nhubbard/MagicPlugins/tree/master/snow)** <br> Get your festive on. Put snow in the background for winter or anti burn-in purposes... your family won't know the difference.

- **[MMM-PIR-Sensor by PaViRo](https://github.com/paviro/MMM-PIR-Sensor)** <br> This module can monitor a PIR motion sensor and put your mirror to sleep if nobody uses it.

- **[MMM-Button by PtrBld](https://github.com/ptrbld/MMM-Button)** <br> Use a button to hide or show different modules via a broadcast message.

- **[MMM-Podcast by PtrBld](https://github.com/ptrbld/MMM-Podcast)** <br> This module can show/hide a video downloaded from a Podcast or a private server (needs static file path). At the moment you can only display the video by clicking a button (use the MMM-Button module).

- **[MMM-Toon by MichMich](https://github.com/MichMich/MMM-Toon)** <br> A Magic Mirror Module for the Toon Thermostat.

- **[MMM-Nest by Mochman](https://github.com/mochman/MMM-Nest)** <br> A Magic Mirror Module for the Nest Thermostat.

- **[MMM-Trello by Jopyth](https://github.com/Jopyth/MMM-Trello)** <br> This module can show [Trello](https://trello.com/) cards on your mirror.

- **[MMM-jokes by pvyParts](https://github.com/pvyParts/MMM-jokes)** <br> A module to load random jokes from the web.

- **[MMM-Flickr by kapsolas](http://bit.ly/MMM-Flickr)** <br> A module to load last 20 images posted to user's Flickr photostream to mirror and animate them; with the need of an API_KEY

- **[MMM-Instagram by kapsolas](http://bit.ly/MMM-Instagram)** <br> A module load the images from a users Instagram feed. The images are displayed on the mirror and animated; it requires an API_KEY

- **[MMM-RandomPhoto by diego-vieira](https://github.com/diego-vieira/MMM-RandomPhoto)** <br> A module that will load a random photo from an URL.

- **[MMM-Strava by ian](https://github.com/ianperrin/MMM-Strava)** <br> A module that displays your activity data from [Strava.com](https://www.strava.com).

- **[MMM-soccer by fewieden](https://github.com/fewieden/MMM-soccer)** <br> A module that displays standings from European Soccer (Football) leagues.

- **[MMM-Formula1 by ian](https://github.com/ianperrin/MMM-Formula1)** <br> A module that displays the driver standings from the current Formula 1 season.

- **[MMM-Olympia by ghlasse](https://github.com/GHLasse/MagicMirror-Olympia-Module)** <br> A module that displays the medals for the current summer olympics.

## Create your own module
If you want to build your own modules, check out the [MagicMirror² Module Development Documentation](https://github.com/MichMich/MagicMirror/tree/develop/modules)