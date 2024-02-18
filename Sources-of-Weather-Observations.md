There is a number of options coded into the AtmoWiz Daemon to display near by weather observations, including an option if you self host a personal weather station.

### WeatherAPI

If you want weather info from [WeatherAPI.com](https://WeatherAPI.com), you can sign up for free, then simply paste the API key into [atmowiz.conf](atmowiz.conf) and the AtmoWiz Daemon will grab your latitude and longitude from the Sensibo API and then it will pull local observations for your area.

### WeeWX and Inigo Plugin

[weeWX](https://weewx.com) allows you to operate a vast array of personal weather stations and then either host the output yourself, or upload to 3rd parties. The [Inigo Plugin](https://github.com/evilbunny2008/weeWXWeatherApp/wiki#installing-the-inigo-data-extension) allows you to export data that can then be read by the AtmoWiz Daemon and displayed on the graphs page.

### uRadMonitor

[uRadMonitor](https://uradmonitor.com) sells air quality and other health related monitoring devices, they also provide and API which can be used to grab the Air Quality Index which is then displayed on the graphs page. By hosting your own weather station and it's output along with a uRadMonitor device you get ultra close readings, instead of being km away from the nearest official weather station

### Bureau of Meteorology -- Australia

The [Bureau of Meteorology](http://www.bom.gov.au) operates a network of 100s of automated weather stations across Australia, you can tap into this data by going to [this page](http://www.bom.gov.au/nsw/observations/nswall.shtml) and selecting a weather site. The scroll down the page to the bottom and you will find a JSON link, simple paste that URL in the [atmowiz.conf](atmowiz.conf) file to get weather reports.

### MetService -- New Zealand

[MetService](https://www.metservice.com) operates a network of automated weather stations across New Zealand, you can easily get data from these stations simply by adding the name of the [town or city](https://www.metservice.com/towns-cities) to your [atmowiz.conf](atmowiz.conf) file. For example, to get observations for Christ Church, you simply put christchurch in your config file.

### OpenWeatherMap

[OpenWeatherMap](https://openweathermap.org) is another source of global weather observations, and again it's simply a matter of signing up for free and then pasting the API key into the [atmowiz.conf](atmowiz.conf) file.

### Open-Meteo

[Open-Meteo](https://Open-Meteo.org) is a free source of global weather observations, however unlike other free options, Open-Meteo doesn't require you to sign up, so it's set as the default observation option.

### Missing Weather Observation Site

Are we missing any sources of observations? [File a feature request](https://github.com/evilbunny2008/AtmoWiz/issues/new?assignees=evilbunny2008&labels=Observation&projects=&template=feature_request.md&title=Missing%20Observation%20Source) and we'll add it right away.