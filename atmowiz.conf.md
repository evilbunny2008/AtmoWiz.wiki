### [sensibo]<br/>
; This is the api key from [Sensibo](https://www.sensibo.com)<br/>
apikey=&lt;apikey from sensibo.com&gt;<br/>
<br/>
; If you have a plus account you can import more than 1 day of data, this will be processed and imported during<br/>
; startup, the more days you choose to import the longer it will take to download and process, and if enough days<br/>
; are downloaded may exceed the amount of available ram in the system. To speed up start-up of AtmoWiz's Daemon<br/>
; set it's suggested that you set this to 1.<br/>
days=1<br/>
<br/>
### [observations]<br/>
; -------------------------------------------------------------------------<br/>
; | For full details about this section hit up the [wiki](Sources-of-Weather-Observations) |<br/>
; -------------------------------------------------------------------------<br/>
; If you want weather info from [WeatherAPI.com](https://WeatherAPI.com), you can sign up for free, then simply paste the API key below.<br/>
; Forecasts are based on the longitude and latitude returned from the Sensibo API.<br/>
weatherapikey=<br/>
<br/>
; If you run your own weather server and use weeWX software and the Inigo plugin you can set the URL below.<br/>
; [weeWX](https://weewx.com) and [Inigo Plugin](https://github.com/evilbunny2008/weeWXWeatherApp/wiki#installing-the-inigo-data-extension)<br/>
inigoURL=<br/>
<br/>
; If you have a [uRadMonitor](https://www.uradmonitor.com) device you can pull the air quality index by filling out the details below:<br/>
urad_userid=<br/>
urad_hash=<br/>
<br/>
; Bureau of Meteorology Australia JSON File, go [here](http://www.bom.gov.au/nsw/observations/nswall.shtml) and select a town/suburb then<br/>
; scroll to the bottom of the page and copy and paste the JSON URL below:<br/>
bomURL=<br/>
<br/>
; [MetService.com](https://www.MetService.com) observations, eg Christ Church is written as christchurch<br/>
metLocation=<br/>
<br/>
; [OpenWeatherMap.org](https://www.OpenWeatherMap.org) observation API key. Forecast will be generated based on the longitude and latitude<br/>
; returned from the Sensibo API<br/>
OWMapikey=<br/>
<br/>
; [Open-Meteo.org](https://www.Open-Meteo.org) provides free observations without needing to sign up. Forecasts are based on the longitude<br/>
; and latitude returned from the Sensibo API. Set to True to enable or False to disable.<br/>
doOpenMeteo=True<br/>
<br/>
### [power]<br/>
; If you have a Cost Current device and wish to log the power being consumed, un-comment and set the port below<br/>
; costCurrentPort=/dev/ttyUSB0<br/>
<br/>
### [mariadb]<br/>
; Set the below to match the details you used to setup the database<br/>
hostname=localhost<br/>
database=atmowiz<br/>
username=atmowiz<br/>
password=&lt;password for local db&gt;<br/>
<br/>
### [system]
uid=1001<br/>
gid=1001<br/>
<br/>
; Set to None to use Sensibo's feels like values<br/>
; Set to au for Australian feels like using BoM formula<br/>
; Set to anything else to use the North American Heat Index and Wind Chill<br/>
country=None<br/>
<br/>
### [cost]<br/>
; Below is an example cost setting for a medium sized split system inverter. You can go [here](https://www.currentforce.com.au/compare-air-conditioners/) or [here](https://airconwa.com.au/air-conditioning-cost-to-run/)<br/>
; to get settings, for or close to your system.<br/>
<br/>
; EER and COP are efficiency values and you may be able to find out the values for your unit at the above websites.<br/>
; For example, a rated cooling capacity of 5.0kW with an EER of 3.3, an aircon will use about 1.5kW of power.<br/>
; Same with COP, a rated heating capacity of 5.5kW with a COP of 3.2, an aircon will use about 1.7kW of power.<br/>
EER=3.3<br/>
COP=3.2<br/>
<br/>
; The rated output capacity of your aircon in kilowatts, it's usually different for heating and cooling.<br/>
cool=5.0<br/>
heat=5.5<br/>
<br/>
; fankw is the average wattage, in kW, to run the fan, in the below example it's 50 watts.<br/>
; offkw is the amount of power consumed, in kW, while off or on standby, the below example is for 12 watts.<br/>
fankw=0.050<br/>
offkw=0.012<br/>
<br/>
; Price per kwHr for peak, shoulder and offpeak, set all 3 to the same value if you pay a flat rate for power<br/>
; The below example means you would pay 40c per kWhr during peak time, 30c per kWhr during shoulder periods,<br/>
; and 20c per kWhr during off peak times.<br/>
peak=0.40<br/>
shoulder=0.30<br/>
offpeak=0.20<br/>
