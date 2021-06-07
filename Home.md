# Smart weather station with RuuviTag, Grafana and custom html content
**Article is still in progress**

Normally RuuviTag and Grafana enabled stations displays current and historic sensor data but nothing more. This smart weather stations displays also 7 hour and 7 days weather forecast for your home location with beautiful icons. This gives you all the information you need with one glance.

My station configuration:
- Raspberry Pi 3 model B+
- One or more RuuviTags sensors (https://ruuvi.com/)
- 10" tablet for displaying data
- Azure cloud for hosting weather forecast API
- Grafana for data graphics
- InfluxDB for storing sensor data

## Instructions
Update Raspberry Pi:

https://www.raspberrypi.org/documentation/raspbian/updating.md
```
$ sudo apt update
$ sudo apt full-upgrade
```

### RuuviCollector
It is good practice to limit RuuviTag measurements data. Otherwise Raspberry Pi SD card may fail sooner than expected because of too many writing operations.
I limited collector to save measurements every one minute:
```
measurementUpdateLimit=60000
```
After changing settings, RuuviCollector service needs to be restarted
```
sudo systemctl restart ruuvi-collector.service
```

### Schedule automatic Pi reboot
It might be good idea to schedule Raspberry Pi to reboot once per day. Otherwise Ruuvi collector might get stuck and wont collect the data anymore.
* Open your terminal.
* Enter the following code:
```
sudo nano /etc/crontab
```
* Type your password and hit 'ENTER'. (It will be invisible.)
* Use the down arrow of your keyboard to scroll your cursor down to lowest hash. (#)
* Hit 'ENTER' to lower it, then use your up arrow to edit between them.
* Add the following line:
```
0  0     * * *   root    reboot
```
* Once you are satisfied with the changes, use CTRL+X to exit.
* You will be asked to accept the changes, to which you hit the 'Y' key on your keyboard.
* Finally, hit the 'ENTER' key to accept the default file name.

Now you are done. Your Raspeberry Pi will reboot every night at midnight.

### Grafana
Make sure you have latest version of Grafana. I uninstalled itcompletely and then installed it again.

https://stackoverflow.com/questions/42904482/how-to-completely-uninstall-grafana/54529406#54529406

Uninstall just grafana:
```
$ sudo apt-get remove grafana
```
Uninstall grafana and its dependencies
```
sudo apt-get remove --auto-remove grafana
```

Install new version of Grafana
https://grafana.com/tutorials/install-grafana-on-raspberry-pi/#3

Follow instructions to setup Raspberry Pi, InfluxDB, Grafana, RuuviTag:

https://medium.com/@ville.alatalo/oma-s%C3%A4%C3%A4asema-ruuvitagilla-ja-grafanalla-25c823f20a20

## Grafana Ajax plugin
Use Grafana Ajax plugin to display custom html from API we build next.
Get plugin from here https://grafana.com/grafana/plugins/ryantxu-ajax-panel
and follow installation instructions https://grafana.com/grafana/plugins/ryantxu-ajax-panel/installation

## Custom API for weather forecast html

Custom API will fetch data from Open weather API (https://openweathermap.org/api/one-call-api). One call API is free. It gives you lots of detailed weather information we can use (Hourly forecast for 48 hours, daily forecast for 7 days, including icons, etc).

Returned HTML should be table formatted and contain no custom css styling. Grafana removes all style attributes. HTML I designed fits well on 10" screen.

## Azure

When you deploy your app to Azure by using Azure Pipelines and .Net 5, you may run into following situation:

Azure App Service Unable to Target 5.0.100 HTTP Error 500.31 - ANCM Failed to Find Native Dependencies

"The specified version of Microsoft.NetCore.App or Microsoft.AspNetCore.App was not found."

To fix this, it is simple configuration. Follow these instructions: https://stackoverflow.com/a/65116533
