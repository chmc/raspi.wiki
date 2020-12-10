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
Custom API will fetch data from Open weather API (https://openweathermap.org/forecast5).

Weather Conditions and icons
https://openweathermap.org/weather-conditions
