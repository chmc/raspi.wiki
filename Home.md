I completed my hobby project with following instructions.

Update Raspberry Pi:

https://www.raspberrypi.org/documentation/raspbian/updating.md
```
$ sudo apt update
$ sudo apt full-upgrade
```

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

I'm going to build custom API which responds to Grafana simpod-json-datasource (https://grafana.com/grafana/plugins/simpod-json-datasource).
Custom API will fetch data from Open weather API (https://openweathermap.org/api/one-call-api). One call API is free. It gives you lots of detailed weather information we can use (Hourly forecast for 48 hours, daily forecast for 7 days etc).

Weather Conditions and icons
https://openweathermap.org/weather-conditions

Icons to separate hourly and daily forecasts I found from Icons8.com (https://icons8.com/). I also use icon directly from this site.

Azure

When you deploy your app to Azure by using Azure Pipelines and .Net 5, you may run into following situation:

Azure App Service Unable to Target 5.0.100 HTTP Error 500.31 - ANCM Failed to Find Native Dependencies

"The specified version of Microsoft.NetCore.App or Microsoft.AspNetCore.App was not found."

To fix this, it is simple configuration. Follow these instructions: https://stackoverflow.com/a/65116533
