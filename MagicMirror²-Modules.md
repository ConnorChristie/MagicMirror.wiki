### Jump to:
- [Default Modules](#default-modules)
- [3rd Party Modules](#3rd-party-modules-sorted-from-a-z)

## Default modules:
The following modules are installed by default.
- [**Clock**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/clock)
- [**Calendar**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/calendar)
- [**Current Weather**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/currentweather)
- [**Weather Forecast**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/weatherforecast)
- [**News Feed**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/newsfeed)
- [**Compliments**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/compliments)
- [**Hello World**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/helloworld)
- [**Alert**](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/alert)

## Optional Modules:
## Installing:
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

## 3rd party module authors
There is always a need for more modules.  Check out the forums to see what people are requesting. If you've created an module, feel free to edit this page and add your module to the list. 

## 3rd party modules (sorted from a-z):
The following modules are created by their respective authors. 

- **[MagicMirror-Module-Template](https://github.com/roramirez/MagicMirror-Module-Template)**<br>  Module to help developers to start building their own modules for the MagicMirror.

- **[MMM-Advent by Jopyth](https://github.com/Jopyth/MMM-Advent)** <br> Display a candle burning down towards a specific date (e.g. an advent candle).

- **[MMM-AirQuality by CFenner](https://github.com/CFenner/MMM-AirQuality)** <br> Display the air quality index for a certain location.

- **[MMM-AlarmClock by fewieden](https://github.com/fewieden/MMM-AlarmClock )** <br> Alarm Clock Module for MagicMirror2. (touch and non-touch)

- **[MMM-Alexa by sakirtemel](https://github.com/sakirtemel/MMM-alexa)** <br> Amazon Alexa integration with using Javascript only.

- **[MMM-awesome-alexa by dolanmiu](https://github.com/dolanmiu/MMM-awesome-alexa)** <br> Easy, hands free Amazon Alexa integration; activated, simply by saying "Alexa".

- **[MMM-Astrology by Cowboysdude](https://github.com/cowboysdude/MMM-Astrology)** <br> Displays daily, weekly or monthly horoscopes for MM2.

- **[MMM-ATM by Mykle1](https://github.com/mykle1/MMM-ATM)** <br> Another Trivia Module? Really?.

- **[MMM-aviationwx by stuloh](https://github.com/stuloh/MMM-aviationwx)** <br> Display aviation weather (METAR) and FAA delay data for continental U.S. airports.

- **[MMM-bergfex.at by nebulx](https://github.com/nebulx29/MMM-bergfex)** <br> Displays snow reports from bergfex.at

- **[MMM-bitcoin by valmassoi](https://github.com/valmassoi/MMM-bitcoin)** <br> Display bitcoin ticker price.

- **[MMM-Button by PtrBld](https://github.com/ptrbld/MMM-Button)** <br> Use a button to hide or show different modules via a broadcast message.

- **[MMM-Buttons by Jopyth](https://github.com/Jopyth/MMM-Buttons)** <br> Connect multiple buttons to send notifications to other modules.

- **[calendar_monthly by KirAsh4](https://github.com/KirAsh4/calendar_monthly/)** <br> Display a compact monthly calendar view.

- **[MMM-Callmonitor-Current-Call by PaViRo](https://github.com/paviro/MMM-Callmonitor-Current-Call)** <br> Extension for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor) (Displays the currently active call)

- **[camera by alexyak](https://github.com/alexyak/camera)** <br> Display a webcamera video feed.

- **[MMM-CARDS by Mykle1](https://github.com/mykle1/MMM-CARDS)** <br> Play 5 Card Stud Poker against your mirror.

- **[MMM-Carousel by barnabycolby](https://github.com/barnabycolby/MMM-Carousel)** <br> Rotate modules, to save space on screen.

- **[MMM-chromecast by flo80](https://github.com/flo80/MMM-chromecast)** <br> A module to directly cast from the MagicMirror server to a chromecast.

- **[MMM-Clash-Royale by ian](https://github.com/ianperrin/MMM-Clash-Royale)** <br> A module that displays random Clash Royale decks.

- **[MMM-Cocktails by Mykle1](https://github.com/mykle1/MMM-Cocktails)** <br> How to make all kinds of mixed drinks - Instructions, ingredients and images. For MagicMirror²

- **[MMM-CrisisInformationSweden by boghammar](https://github.com/boghammar/MMM-CrisisInformationSweden)** <br> News feed from the **Swedish** Government Crisis Information (Krisinformation.se).

- **[MMM-DailyBibleVerse by Arthur Garza](https://github.com/arthurgarzajr/MMM-DailyBibleVerse.git)** <br> A module that displays the verse of the day from www.biblegateway.com.

- **[DailyXKCD by Blastitt](https://github.com/Blastitt/DailyXKCD)** <br> Displays the daily XKCD web comic.

- **[MMM-DCMetroTrainTimes by AdamMoses-GitHub](https://github.com/AdamMoses-GitHub/MMM-DCMetroTrainTimes)** <br> Displays the arrival time of trains to any station in the Washington DC subway metro system (WMATA) as well as incidents reported for any of the line colors.

- **[MMM-dht22 by nebulx29](https://github.com/nebulx29/MMM-dht22)** <br> displays temperature/humidity readings from DHT22 sensor connected via GPIOs

- **[MMM-DHT22 by Bangee44](https://github.com/Bangee44/MMM-DHT22)** <br> Monitor the temperature and the humidity from a DHT22-Sensor on your Magic Mirror

- **[MMM-DHT by bernardpletikosa](https://github.com/bernardpletikosa/MMM-DHT-Sensor)** <br> displays temperature/humidity readings from DHT11 sensor

- **[MMM-DVB by skastenholz](https://github.com/skastenholz/MMM-DVB)** <br> Station monitor for the Dresden/Germany local transport (DVB) bus, tram and train system.

- **[MMM-DWD-WarnWeather by LukeSkywalker92](https://github.com/LukeSkywalker92/MMM-DWD-WarnWeather)** <br> Displays weather warnings for Germany.

- **[MMM-EARTH by Mykle1](https://github.com/mykle1/MMM-EARTH)** <br> Watch the sunlit side of Earth as it rotates.
See how we look - from 1,000,000 miles away!

- **[MMM-EasyPix by Mykle1](https://github.com/mykle1/MMM-EasyPix)** <br> The easiest way to show pictures on your mirror.

- **[MMM-EFA-departures](https://github.com/Dom1n1c/MMM-EFA-departures)** <br> Station monitor for local transport companies using the EFA system.

- **[email-mirror by ronny3050](https://github.com/ronny3050/email-mirror)** <br> Display incoming emails.

- **[MMM-ethereum by Deathrid3r747](https://github.com/Deathrid3r747/MMM-ethereum)** <br> Display ticker with ethereum USD price

- **[MMM-Events by Mykle1](https://github.com/mykle1/MMM-Events)** <br> Upcoming events in your city. Concerts, Performances, Comedy Shows, Sporting Events, Theatre, Exhibits, Art Galleries, Museums, Festivals, Food & Drink and many more.

- **[MMM-EyeCandy by Mykle1](https://github.com/mykle1/MMM-EyeCandy)** <br> Add some EyeCandy to your mirror. You can even choose your own local images or internet images.

- **[MMM-FAA-Delay by nigel-daniels](https://github.com/nigel-daniels/MMM-FAA-Delay)** <br> Display information published by the FAA on delays and weather conditions at some US airports.

- **[MMM-Facial-Recognition by PaViRo](https://github.com/paviro/MMM-Facial-Recognition)** <br> Facial recognition and module swapping based on the current user ...

- **[MMM-FHEM by BenRoe](https://github.com/BenRoe/MMM-FHEM)** <br> Display Readings/Values from your FHEM device like temperature or humidity.

- **[MMM-fitbit by SVendittelli](https://github.com/SVendittelli/MMM-fitbit)** <br> Display your Fitbit statistics.

- **[MMM-Flickr by kapsolas](http://bit.ly/MMM-Flickr)** <br> A module to load last 20 images posted to user's Flickr photostream to mirror and animate them; with the need of an API_KEY

- **[MMM-forecast-io by dmcinnes](https://github.com/dmcinnes/MMM-forecast-io)** <br> Display weather based on forecast API.

- **[MMM-Formula1 by ian](https://github.com/ianperrin/MMM-Formula1)** <br> A module that displays the driver standings from the current Formula 1 season.

- **[MMM-Fortune by Mykle1](https://github.com/mykle1/MMM-Fortune)** <br> A fortune cookie for your MagicMirror.

- **[MMM-FreeBox-Monitor by tataille](https://github.com/tataille/MMM-FreeBox-Monitor)** <br> Display data from your FreeBox v6 server (Revolution) from the french ISP free.

- **[MMM-FRITZ-Box-Callmonitor by PaViRo](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor)** <br> FRITZ!Box Callmonitor (Display an alert when someone is calling and offers a call history...)

- **[MMM-Fuel by fewieden](https://github.com/fewieden/MMM-Fuel)** <br> Display Gas Station prices.

- **[MMM-Globe by LukeSkywalker92](https://github.com/LukeSkywalker92/MMM-Globe)** <br> Displays live image of our planet.

- **[MMM-GoogleAssistant by gauravsacc](https://github.com/gauravsacc/MMM-GoogleAssistant)** <br> Google Assistant integration using python library. Activated using hotword 'Ok Google'

- **[MMM-googlemaps by sp4ceman](https://github.com/sp4ceman/MMM-googlemaps)** <br> Displays a google map of an origin and destination

- **[MMM-GPSWeather by mochman](https://github.com/mochman/MMM-GPSWeather)** <br> Display weather from a self-updated GPS Location.

- **[MMM-Hello-Mirror by Matzefication](https://github.com/Matzefication/MMM-Hello-Mirror)** <br> Voice-Control for the MagicMirror based on Google Speech Recognizer (annyang). Send a notification to all other modules on voice detection.

- **[MMM-HH-LocalTransport by georg90](https://github.com/georg90/MMM-HH-LocalTransport)** <br> Display local transport in Hamburg/Germany.

- **[mm-hide-all by masters1222](https://github.com/masters1222/mm-hide-all)** <br> Hide all modules on your screen.

- **[MMM-History by Cowboysdude](https://github.com/cowboysdude/MMM-History)** <br> Displays History that happened on today's date.

- **[MMM-Hive](https://github.com/flick116/MMM-Hive)** <br> Displays Hive (British Gas) inside / outside temperature.

- **[MMM-horoscope](https://github.com/morozgrafix/MMM-horoscope)** <br> Displays Daily Horoscope.

- **[MMM-HTTPRequestDisplay by Eunanibus](https://github.com/Eunanibus/MMM-HTTPRequestDisplay)** <br> Display XML data from a HTTP response.

- **[MMM-HK-KMB](https://github.com/winstonma/MMM-HK-KMB)** <br> Display the KMB Estimated Time of Arrival in Hong Kong.

- **[MMM-HK-Transport](https://github.com/winstonma/MMM-HK-Transport)** <br> Display the transport info in Hong Kong.

- **[MMM-Hue by MitchSS](https://github.com/MitchSS/MMM-Hue)** <br> Display the status of groups or lights in your Philips Hue setup.

- **[MMM-iCloud-Client by Bitte-ein-Bit](https://github.com/bitte-ein-bit/MMM-iCloud-Client)** <br> Load iCloud addressbook and provide birthday iCal feed for calendar module and addressbook for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor).

- **[MMM-iHaveBeenThere by basti0001](https://github.com/basti0001/MMM-iHaveBeenThere)** <br> Visulizes your places where you have been traveled..or intend to go.......or or or.

- **[iFrame by desertblade](https://github.com/desertblade/iFrame)** <br> A simple way to add an iFrame of any web content to your MagicMirror.  Seem to be abandoned. 

- **[MMM-iFrame by alberttwong](https://github.com/alberttwong/MMM-iFrame)** <br> A simple way to add an iFrame of any web content to your MagicMirror.  Supports multiple URLs and will rotate between them.  Works with static pages or streams like Nest Cam, D-Link Cameras, Twitch.tv, YouTube and more.

- **[MMM-IndoorTemp by sebastianhodapp](https://github.com/sebastianhodapp/MMM-IndoorTemp)** <br> The module emits the notification "INDOOR_TEMPERATURE" to display the indoor temperature received via a subscribed MQTT topic in the default [Current Weather module](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/currentweather).

- **[MMM-Instagram by kapsolas](http://bit.ly/MMM-Instagram)** <br> A module load the images from a users Instagram feed. The images are displayed on the mirror and animated; it requires an API_KEY

- **[internet-monitor by ronny3050](https://github.com/ronny3050/internet-monitor)** <br> Display internet statistics such as strength and speed information.

- **[MMM-ip by fewieden](https://github.com/fewieden/MMM-ip)** <br> Display IPv4/IPv6 Network Address.

- **[MMM-IPCam by RedNax67](https://github.com/RedNax67/MMM-IPCam)** <br> Display ipcam feed on MagicMirror.

- **[MMM-ISY by shbatm](https://github.com/shbatm/MMM-ISY)** <br> Display status of lights and variables on a floor plan connected to an ISY-994i Device.

- **[MMM-JEOPARDY by Mykle1](https://github.com/mykle1/MMM-JEOPARDY)** <br> Spanning more than 40 years, the widely popular game show comes to your Magic Mirror. With more than 156,800 clues and answers from the show.

- **[MMM-json-feed by amcolash](https://github.com/amcolash/MMM-json-feed)** <br> Display data from any JSON source.

- **[MMM-JSONStatusChecker by shbatm](https://github.com/shbatm/MMM-JSONStatusChecker)** <br> Display a True/False status from any JSON source (e.g. VPN Connected/Disconnected).

- **[MMM-jokes by pvyParts](https://github.com/pvyParts/MMM-jokes)** <br> A module to load random jokes from the web.

- **[MMM-KeyBindings by shbatm](https://github.com/shbatm/MMM-KeyBindings)** <br> A module for getting bluetooth remote control and keyboard inputs

- **[MMM-kudos by thomo](https://github.com/thomo/MMM-kudos)** <br> Compliment clone - allows to define when (at which hour) the used kudo(compliment) subset will change and you can define further subsets - up to one for each hour.

- **[MMM-KVV by yo-less](https://github.com/yo-less/MMM-KVV)** <br> Station monitor for the Karlsruhe/Germany local transport (KVV) bus, tram and train system.

- **[MMM-Launch by Mykle1](https://github.com/mykle1/MMM-Launch)** <br> Ever wonder just how often mankind is launching things into space? Once a year? Twice? WRONG! On a daily basis. Often, several times a day! Don’t believe it? Neither did I.

- **[MMM-LocalTransport by CFenner](https://github.com/CFenner/MMM-LocalTransport)** <br> Display the next public transport connections for a certain route.

- **[MMM-Lottery by Mykle1](https://github.com/mykle1/MMM-Lottery)** <br> A MagicMirror module that gives you truly random lottery numbers, coinciding with many International lotteries.

- **[MMM-Lunartic by Mykle1](https://github.com/mykle1/MMM-Lunartic)** <br> Up to the minute information about our Lunar partner, with a splash of EyeCandy, to boot!

- **[MMM-max by mirko3000](https://github.com/mirko3000/MMM-max)** <br> Displays the status of you MAX! radiator thermostats via the MAX! cube gateway.

- **[MMM-MBTA by edward-shen](https://github.com/edward-shen/MMM-MBTA)** <br> Displays information about a Massachusetts Bay Transportation Authority (MBTA) station, including upcoming arrivals and alerts and warnings.

- **[MMM-meteoblueCurrent by Bangee44](https://github.com/Bangee44/MMM-meteoblueCurrent)** <br> Display current weather based on the Meteoblue.com API.

- **[MMM-MirrorMirrorOnTheWall by joanaz](https://github.com/joanaz/MMM-MirrorMirrorOnTheWall)** <br> Alexa voice control to show/hide modules, search for images or Youtube video, and display them with the search term on the mirror.

- **[MMM-ModuleScheduler by ianperrin](https://github.com/ianperrin/MMM-ModuleScheduler)** <br> Create schedules to control when other modules are shown, hidden or dimmed and to send notifications to other modules.

- **[motiondetector by alexyak](https://github.com/alexyak/motiondetector)** <br> Camera based motion detector.

- **[MMM-MovieInfo by fewieden](https://github.com/fewieden/MMM-MovieInfo)** <br> Display information about upcoming movies (title, cover, genre, rating, plot) or discover movies with custom filters.

- **[MMM-MovieListings by Tueti](https://github.com/Tueti/MMM-MovieListings)** <br> Displays the currently airing top movies in theaters around you.

- **[MMM-MPR121 by PatriceG](https://github.com/PatriceG/MMM-MPR121)** <br> Connects multiple touch (capacitive) buttons via a MPR121 touch controller to send notifications to other modules (based on MMM-Buttons)

- **[mm-music-player by masters1222](https://github.com/masters1222/mm-music-player)** <br> Simple player to play your music.

- **[MMM-mvgmunich by mrVragec](https://github.com/mrVragec/MMM-mvgmunich)** <br> Displays the public transport information for Munich - Germany.

- **[MMM-MyCalendar by Jeff Clarke](https://github.com/jclarke0000/MMM-MyCalendar)** <br> Same functionality as the default Calendar app but different display formatting.

- **[MMM-MyCommute by Jeff Clarke](https://github.com/jclarke0000/MMM-MyCommute)** <br> Displays your commute times to several destinations.  Highly configurable.

- **[MMM-MyTTC by Jeff Clarke](https://github.com/jclarke0000/MMM-MyTTC)** <br> Displays Toronto Transit schedule for your selected routes and stops.

- **[MMM-MyWastePickup by Jeff Clarke](https://github.com/jclarke0000/MMM-MyWastePickup)** <br> Displays your schedule for Toronto curb-side waste collection.

- **[MMM-MyWeather by Jeff Clarke](https://github.com/jclarke0000/MMM-MyWeather)** <br> Fork of MMM-WunderGround, with a few more display options and slightly different formatting.

- **[MMM-NASA by Mykle1](https://github.com/mykle1/MMM-NASA)** <br> Stunning imagery and information about your universe. Choose from a host of categories. Looks amazing on your mirror!

- **[MMM-nagios by qistoph](https://github.com/qistoph/MMM-nagios)** <br> A Magic Mirror Module for Nagios.

- **[MMM-nasaastropic by nebulx29](https://github.com/nebulx29/MMM-nasaastropic)** <br> A Magic Mirror Module displaying NASA's astronomy picture of the day.

- **[MMM-NEO by Mykle1](https://github.com/mykle1/MMM-NEO)** <br> Near Earth Objects passing by our planet this week. Be afraid. Be VERY afraid!

- **[MMM-Nest by Mochman](https://github.com/mochman/MMM-Nest)** <br> A Magic Mirror Module for the Nest Thermostat.

- **[MMM-NesteBussAtB by ottopaulsen](https://github.com/ottopaulsen/MMM-NesteBussAtB)** <br> A Magic Mirror Module that shows how many minutes until the next bus(es) goes from given bus stops.

- **[MMM-Netatmo by CFenner](https://github.com/CFenner/MMM-Netatmo)** <br> Display your Netatmo in/outdoor weather station data on your MagicMirror.

- **[MMM-NetworkScanner by ianperrin](https://github.com/ianperrin/MMM-NetworkScanner)** <br> Display the status of devices on the network based on their MAC address

- **[MMM-nextbike by yo-less](https://github.com/yo-less/MMM-nextbike)** <br> Station monitor for the nextbike bike-sharing network.

- **[MMM-NFL by fewieden](https://github.com/fewieden/MMM-NFL)** <br> Display scores of National Football League (optional voice-control).

- **[MMM-NHL by fewieden](https://github.com/fewieden/MMM-NHL)** <br> Display scores of National Hockey League.

- **[MMM-NoteTaker by joanaz](https://github.com/joanaz/MMM-NoteTaker)** <br> Display your notes stored by Alexa skill [Note Taker](https://github.com/joanaz/AS-NoteTaker).

- **[MMM-nstreinen by qistoph](https://github.com/qistoph/MMM-nstreinen)** <br> Shows informantion on trains departuring a configurable Dutch trainstation.

- **[MMM-Olympia by ghlasse](https://github.com/GHLasse/MagicMirror-Olympia-Module)** <br> A module that displays the medals for the current summer olympics.

- **[MMM-OlympicGames by fewieden](https://github.com/fewieden/MMM-OlympicGames)** <br> Displays the medals for olympic games in Rio.

- **[MMM-OnScreenMenu by shbatm](https://github.com/shbatm/MMM-OnScreenMenu)** <br> Simple On-Screen Menu for controlling the MagicMirror²

- **[MMM-openhabfloorplan by paphko](https://github.com/paphko/mmm-openhabfloorplan)** <br> Show lights and window states on a floorplan of an openhab server.

- **[MMM-OpenTherm by RedNax67](https://github.com/RedNax67/MMM-OpenTherm)** <br> Display information from your OpenTherm gateway.

- **[MMM-OsloCityBike by TobbenTM](https://github.com/TobbenTM/MMM-OsloCityBike)** <br> Shows nearby CityBike stations in Oslo, and the number of bikes available at each.

- **[MMM-page-indicator by edward-shen](https://github.com/edward-shen/MMM-page-indicator)** <br> A helper module to display what page you're on. Intended to be used with other modules that rotate out modules.

- **[MMM-pages by edward-shen](https://github.com/edward-shen/MMM-page-indicator)** <br> A module that allows you to rotate out pages of modules!

- **[MMM-Paris-RATP-PG by da4throux](https://github.com/da4throux/MMM-Paris-RATP-PG)** <br> time to the next buses, metros, rers & tramways leaving a list stations for Paris (RATP), along with the traffic status for selected lines, along with Velib stations availability for bikes or spaces, and the trend over a day.

- **[MMM-pekavm by ytmytm](https://github.com/ytmytm/MMM-pekavm)** <br> Station monitor for tram and bus system in Poznań.

- **[MMM-pihole-stats by SheyaBernstein](https://github.com/sheyabernstein/MMM-pihole-stats)** <br> Display stats from Pi-Hole DNS ad blocking.

- **[phone-notification-mirror by ronny3050](https://github.com/ronny3050/phone-notification-mirror)** <br> Displays and alerts mirror users on new phone notifications.

- **[MMM-Ping by CFenner](https://github.com/CFenner/MagicMirror-Ping-Module)** <br> Display the mirrors connection status.

- **[MMM-ping by fewieden](https://github.com/fewieden/MMM-ping)** <br> Display status from website/ip's.

- **[MMM-PIR-Sensor by PaViRo](https://github.com/paviro/MMM-PIR-Sensor)** <br> This module can monitor a PIR motion sensor and put your mirror to sleep if nobody uses it.

- **[planetrise by croxis](https://github.com/croxis/planetrise)** <br> Display the rise and set times of the planets.

- **[MMM-PlexDeck by RobertShippey](https://github.com/RobertShippey/MMM-PlexDeck)** <br> Show "On Deck" titles from your local Plex Media Server

- **[PlutoTime by croxis](https://github.com/croxis/PlutoTime)** <br> Display the next time on a clear morning or evening that you can go outside and experience the brightness of high noon on Pluto.

- **[MMM-Podcast by PtrBld](https://github.com/ptrbld/MMM-Podcast)** <br> This module can show/hide a video downloaded from a Podcast or a private server (needs static file path). At the moment you can only display the video by clicking a button (use the MMM-Button module).

- **[MMM-PrayerTime by Slamet PS](https://github.com/slametps/MMM-PrayerTime)** <br> Displays moslem praying time with Adhan recital.

- **[MMM-PublicTransportBerlin by deg0nz](https://github.com/deg0nz/MMM-PublicTransportBerlin)** <br> Display departures for public transport in Berlin and Brandenburg (Covers VBB Area).

- **[MMM-PublicTransportDB by olexs](https://github.com/olexs/MMM-PublicTransportDB)** <br> Display departures for public transport in Germany using db-hafas data (Deutsche Bahn). Includes most local networks with buses, trams etc., however will less details than other modules that use local network APIs directly (e.g. RMV has no real-time delay data, only scheduled departures).

- **[MMM-RandomPhoto by diego-vieira](https://github.com/diego-vieira/MMM-RandomPhoto)** <br> A module that will load a random photo from an URL.

- **[MMM-RandomQuranAyah by Slamet PS](https://github.com/slametps/MMM-RandomQuranAyah)** <br> Display ayah/verse of Qur'an randomly.

- **[random_quotes by KirAsh4](https://github.com/KirAsh4/random_quotes/)** <br> Display random quotes from brainyquote.

- **[MMM-Recipe by Cowboysdude](https://github.com/cowboysdude/MMM-Recipe)** <br> Displays a new recipe everyday on your MM2.

- **[MMM-Remote-Control by Jopyth](https://github.com/Jopyth/MMM-Remote-Control)** <br> Cleanly shutdown (or reboot) your mirror, edit which modules are shown on your mirror and turn your monitor off and on from a simple website, i.e. from your smartphone.

- **[DWD-RealtimeIrishRail by archerydwd](https://github.com/archerydwd/DWD-RealtimeIrishRail)** <br> Display Realtime Irish Rail data for a targeted station.

- **[MMM-Rest by Tuxdiver](https://github.com/Tuxdiver/MMM-Rest)** <br> Fetching REST data and display them on the mirror.

- **[MMM-RNV by yawns](https://github.com/yawnsde/MMM-RNV)** <br> Monitor a given station in the RNV traffic network

- **[MMM-RottenTomatoes by AdamMoses-GitHub](https://github.com/AdamMoses-GitHub/MMM-RottenTomatoes)** <br> Displays the Rotten Tomatoes meter score for the current box office and movies coming soon. 

- **[MMM-RSS-FEED by taolanoz](https://github.com/Taolanoz/MMM-RSS-FEED)** <br>  Display any RSS feed

- **[MMM-RTSPStream by shbatm](https://github.com/shbatm/MMM-RTSPStream)** <br> Show RTSP video stream(s) from one or more security cameras.

- **[MMM-Ruter by CatoAntonsen](https://github.com/CatoAntonsen/MMM-Ruter)** <br> Display public transport information for Oslo and Akershus in Norway

- **[MMM-ScottishPremierLeague by fewieden](https://github.com/fewieden/MMM-ScottishPremierLeague)** <br> Display scottish premiere league standings.

- **[MMM-Scrobbler by PtrBld](https://github.com/PtrBld/MMM-Scrobbler)** <br> Display the current playing song from Spotify, ITunes and Co.

- **[MMM-shabbat by SheyaBernstein](https://github.com/sheyabernstein/MMM-shabbat)** <br> Display shabbat times for the current week and optionally hide all modules.

- **[MMM-ShipmentTracking by fewieden](https://github.com/fewieden/MMM-ShipmentTracking)** <br> Display your shipment tracking status.

- **[MMM-SimpleLogo by frdteknikelektro](https://github.com/frdteknikelektro/MMM-SimpleLogo)** <br> Simply displays logo with local image file path or url.

- **[MMM-SL-PublicTransport by boghammar](https://github.com/boghammar/MMM-SL-PublicTransport)** <br> Display public transport in Stockholm/**Sweden**.

- **[MMM-SmokedMirror by Santanachia](https://github.com/Santanachia/MMM-SmokedMirror)** <br> Air pollution in Polish cities.

- **[Snow by nhubbard](https://github.com/nhubbard/MagicPlugins/tree/master/snow)** <br> Get your festive on. Put snow in the background for winter or anti burn-in purposes... your family won't know the difference.

- **[MMM-Snow by MichMich](https://github.com/MichMich/MMM-Snow)** <br> More realistic snow plugin to improve your winter experience

- **[MMM-soccer by fewieden](https://github.com/fewieden/MMM-soccer)** <br> A module that displays standings from European Soccer (Football) leagues. (optional voice-control)

- **[MMM-SoccerLiveScore by LukeSkywalker92](https://github.com/LukeSkywalker92/MMM-SoccerLiveScore)** <br> A module that displays live scores of your favorite soccer leagues/competitions.

- **[MMM-Solar by tkrywit](https://github.com/tkrywit/MMM-Solar)** <br> Display statistics from your Enphase Energy microinverter PV system.

- **[MMM-Sonos by CFenner](https://github.com/CFenner/MMM-Sonos)** <br> Display the currently playing track of your Sonos system.

- **[MMM-SpotifyConnectUI by CatoAntonsen](https://github.com/CatoAntonsen/MMM-SpotifyConnectUI)** <br> Display information from Spotify Connect e.g. cover, artist and track information.

- **[MMM-stib by danito](https://github.com/danito/MMM-stib)** <br> Display the next transports for any given STIB (Brussel/Belgium) station.

- **[stocks by alexyak](https://github.com/alexyak/stocks)** <br> Display a scrolling stocks ticker.

- **[MMM-Stock by hakanmhmd](https://github.com/hakanmhmd/MMM-Stock)** <br> Displays current stock prices of companies using YAHHO FINANCE API...

- **[MMM-StorH by SkogDev](https://github.com/SkogDev/MMM-StorH)** <br> A shopping list module for users of the StorH app.

- **[MMM-Strava by ian](https://github.com/ianperrin/MMM-Strava)** <br> A module that displays your activity data from [Strava.com](https://www.strava.com).

- **[MMM-Swipe by mochman](https://github.com/mochman/MMM-Swipe)** <br> Uses 2 HC-SR04 ultrasonic sensors to determing hand position to produce a "Swipe Left", "Swipe Right", or "Press".

- **[MMM-swisstransport by Bangee44](https://github.com/Bangee44/MMM-swisstransport)** <br> Display train departures from your favourit trainstation.

- **[MMM-PublicTransportVVO](https://github.com/ChristianGeie/MMM-PublicTransportVVO)** <br> Display live departures from public passenger transport service of the 'Verkehrsverbund Oberelbe' (VVO).

- **[MMM-synology-ds by Thlb](https://github.com/Thlb/MMM-synology-ds)** <br> Display Synology Download Station tasks on your MagicMirror.

- **[MMM-syslog by paviro](https://github.com/paviro/MMM-syslog)** <br> API for sending notifications to your mirror.

- **[MMM-SystemStats by BenRoe](https://github.com/BenRoe/MMM-SystemStats)** <br> Shows Raspberry Pi system stats like CPU temperature, free Ram, System load, and Uptime.

- **[MMM-SystemTemperature by MichMich](https://github.com/MichMich/mmm-systemtemperature)** <br> Display your Raspberry Pi's processor temperature on your MagicMirror.

- **[MMM-teamspeak3 by Thlb](https://github.com/Thlb/MMM-teamspeak3)** <br> Display client list of a Teamspeak3 server on your MagicMirror.

- **[MMM-temp-ds18b20 by Thlb](https://github.com/Thlb/MMM-temp-ds18b20)** <br> Display DS18B20 sensor's temperature on your MagicMirror.

- **[MMM-TFL-Arrivals](https://github.com/ryck/MMM-TFL-Arrivals)** <br> This module gets real time arrival predictions for specifc stops using the TfL API.

- **[MMM-Todoist by CBrooker](https://github.com/cbrooker/MMM-Todoist)** <br> Displays your todos from Todoist on  your MagicMirror.

- **[MMM-Toon by MichMich](https://github.com/MichMich/MMM-Toon)** <br> A Magic Mirror Module for the Toon Thermostat.

- **[MMM-Traffic by SamLewis0602](https://github.com/SamLewis0602/MMM-Traffic)** <br> Display commute travel time with current traffic conditions factored in. Can be used for driving, biking, walking, and public transit.

- **[MMM-TrainConnections by Bangee44](https://github.com/Bangee44/MMM-TrainConnections)** <br> Display trains from your favourit departure station to any destination in Europe.

- **[MMM-Trello by Jopyth](https://github.com/Jopyth/MMM-Trello)** <br> This module can show [Trello](https://trello.com/) cards on your mirror.

- **[MMM-TTS by fewieden](https://github.com/fewieden/MMM-TTS)** <br> Offline Text-To-Speech based on festival.

- **[MMM-TweetsByTimelineOrList by AdamMoses-GitHub](https://github.com/AdamMoses-GitHub/MMM-TweetsByTimelineOrList)** <br> Displays tweets a few at a time from a user's home timeline or list.

- **[twitControl by Blastitt](https://github.com/Blastitt/twitControl)** <br> Display your Twitter feed.

- **[MMM-TwitterTrendsByPlace by AdamMoses-GitHub](https://github.com/AdamMoses-GitHub/MMM-TwitterTrendsByPlace)** <br> Displays the Twitter Trending Topics for a given place or city, as well as showing the tweet volume for each topic.

- **[MMM-UKNationalRail by nwootton](https://github.com/nwootton/MMM-UKNationalRail)** <br> This module displays LIVE UK National Rail train arrivals & departures from a specified station.

- **[MMM-UKLiveBusStopInfo by nwootton](https://github.com/nwootton/MMM-UKLiveBusStopInfo)** <br> This module displays LIVE UK information about a specific bus stop and the routes that serve it.

- **[MMM-updateFromStdOut by msteinkogler](https://github.com/MichMich/MagicMirror/tree/develop/modules)** <br> Display temperature readings from a USB DVB-T stick acting as a 433Mhz SDR, receiving input from a cheap wireless weather sensor (GT-WT-01).

- **[MMM-uptimerobot by mrVragec](https://github.com/mrVragec/MMM-uptimerobot)** <br> Display monitor data (online/offline detection) from https://uptimerobot.com/.

- **[MMM-Vindsiden by erikmohn](https://github.com/erikmohn/MMM-Vindsiden)** <br> Display weather data from weather stations available at vindsiden.no(Norway)...

- **[magic-mirror-voice by whyjustin](https://github.com/whyjustin/magic-mirror-voice)** <br> Voice control based on based on Sphinx and Alexa.

- **[MMM-voice by fewieden](https://github.com/fewieden/MMM-voice)** <br> Offline Voice Recognition Module for MagicMirror2, with ability to control other modules, based on pocketsphinx.

- **[voicecontrol by alexyak](https://github.com/alexyak/voicecontrol)** <br> Voice control based on snowboy.

- **[MMM-Voice-Control by dr4ke616](https://github.com/dr4ke616/MMM-Voice-Control)** <br> Voice control based on annyang.

- **[MMM-vvsDeparture by niklaskappler](https://github.com/niklaskappler/MMM-vvsDeparture)** <br> Display departures for public transport in Stuttgart (Covers VVS Area).

- **[MMM-WatchDog by MichMich](https://github.com/MichMich/MMM-WatchDog)** <br> Keeps an eye on your UI and quits app in case the UI crashes. If you combine this with the PM2 process manager, MM2 will automaticly restart after a UI failure.

- **[MMM-weatherchart by paphko](https://github.com/paphko/mmm-weatherchart)** <br> Display a weather diagram provided by yr.no.

- **[MMM-WienerLinien by fewieden](https://github.com/fewieden/MMM-WienerLinien)** <br> Display Public Transport timetable of Vienna/Austria.

- **[MMM-wordnik by Vendittelli](https://github.com/SVendittelli/MMM-wordnik)** <br> Get the word of the day, its definition, and origin ...

- **[MMM-WorldTides by yawns](https://github.com/yawnsde/MMM-WorldTides)** <br> Displays low and high water time predictions for a given tide station, derived from worldtides.info

- **[wuforecast by MattLugar](https://github.com/MattLugar/wuforecast)** <br> Weather Underground Forecast Module Retrieves forecast from Weather Underground. Also adds a percentage probability of precipitation to forecast display.

- **[MMM-WunderGround by RedNax67](https://github.com/RedNax67/MMM-WunderGround)** <br> Display weather based on wunderground API.

- **[MMM-Wunderlist by PaViRo](https://github.com/paviro/MMM-Wunderlist)** <br> Displays your Wunderlist todos on your mirror ...

- **[MMM-Wunderlist-Enhanced by DaveRicher](https://github.com/funsocietyirc/MMM-Wunderlist-Enhanced)** <br> A modified MMM-Wunderlist that allows you to create sub groupings using multiple lists...

- **[MMM-YouLess by QNimbus](https://github.com/QNimbus/MMM-YouLess)** <br> This module reads from a YouLess energy meter in your network to display realtime energy usage information.

- **[MMM-YrNow by Yr](https://github.com/Yr/MMM-YrNow)** <br> The official Yr Nowcast module for MagicMirror², which displays data from [Yr](http://yr.no). Nowcast data is only available for some Norwegian locations covered by the Norwegian weather radars. Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute.

- **[MMM-YrThen by fmandal](https://github.com/fmandal/MMM-YrThen)** <br> Displays weather forecast from [Yr](http://yr.no). Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute.


## Create your own module
If you want to build your own modules, check out the [MagicMirror² Module Development Documentation](https://github.com/MichMich/MagicMirror/tree/develop/modules).   When you're done, just edit this page and add your module to the list!