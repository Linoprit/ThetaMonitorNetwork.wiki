# ThetaMonitor Wiki

In short, what this thing does: 
Several slaves measure temperature, with DS18B20 network and send their results to a master-station, via NRF24 modules. The master-station is connected to a Raspi, which hosts a database and a PHP-Server (LAMP-Config). With a browser, you can graphically look at the temperature-profile of the last 24h. In the database every measurement is stored in 5 minute intervals. Also the slaves can drive a relay, to which a heating can be connected.

This project uses STM32F103C8T BluePill Boards as Basis, the code is mainly written in C++. 
The project can be imported into CubeIDE, the eclipse project files are stored in the repo.

The TemperatureMonitor (or Theta-Monitor) runs fine since some years now. Due to some instabilities with DS18B20 measurement, desired sensor extension, etc., I will develop this thing further.

System view:

<img src="https://raw.githubusercontent.com/Linoprit/TemperatureMonitor/solut2021/doc/ressources/topologie_01.png" width="600" />

Example of a Temperature-plot:

<img src="https://raw.githubusercontent.com/Linoprit/TemperatureMonitor/solut2021/doc/ressources/thetaPlotExample.png" width="600" />

