# time stacken notes
General steps
* [install dependencies](#install-dependencies): 
  * [mosquitto](#install-mosquitto)
  * [Influx](#install-influx)
  * [Grafana](#install-grafana)
* [setup a time-series database](#setup-influx)
* [setup grafana with the database](#setup-grafana)
* [add the database to node-red](#setup-nodered)
* stream data to the database
* create dashboard 

## references & links

* [guti.in's rtl sdr pi tig](https://guti.in/posts/2020-07-11-rtl-sdr-rpi-influxdb-temperature-monitoring/)

## install dependencies

Always good to start with an up-to-date system:

```
sudo apt update && sudo apt upgrade -y
```

### install mosquito

```
sudo apt install mosquitto mosquitto-clients -y
sudo systemctl enable mosquitto
sudo system start mosquitto
```
One that is complete you've got a mosquitto MQTT server running on localhost.

### install influx

```
sudo apt install influxdb
sudo systemctl enable influxdb
sudo systemctl start influxdb
```

### install grafana

```
sudo apt-get install -y apt-transport-https
sudo apt-get install -y software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/enterprise/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install grafana
```

```
sudo systemctl daemon-reload
sudo systemctl start grafana-server
sudo systemctl enable grafana-server.service
sudo systemctl status grafana-server
```

## install telegraph

```
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
DISTRIB_ID=$(lsb_release -c -s)
echo "deb https://repos.influxdata.com/debian ${DISTRIB_ID} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list

sudo apt-get update
sudo apt-get install telegraf
sudo systemctl enable telegraf
sudo systemctl start telegraf
```

## setup influx

The configuration file `/etc/influxdb/influxdb.conf` can be used to enable/disable lots of features.

* ensure HTTP enabled
* bind to standard port
* create users (optional for playgrounds)
  * create an admin user
  * create a data provider user (writer)
  * create a data consumer user (reader)

You can connect to the influx server command line console by typing `influx` whereupon you can do a few key comments;
* `show databases`
* `use <a database>`
* `create <a database>`

See the [query language spec](https://docs.influxdata.com/influxdb/v1.8/query_language/spec/) for more details.

```
influx
> show databases
# If you don't have a database named `testing` create one:
> create database testing
> use database testing
```

## setup telegraf

```
sudo nano /etc/telegraph/telegraph.conf
```

add the following at the bottom of the file
```
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  connection_timeout = "30s"
  qos = 0
  topics = [ "rtl_433/#" ]
  client_id = "telegraf"
  persistent_session = false
  data_format = "json"
[[outputs.influxdb]]
  urls = ["http://127.0.0.1:8086"]
  database = "testing"
  user_agent = "telegraf"
```

```
sudo systemctl restart telegraf
```

## setup grafana

Login to grafana on port 3000. The first time you login as `admin` and password `admin`. Change the password!

Configuration menu (sidebar) -> Data Sources -> Add data source -> InfluxDB 
URL: HTTP://localhost:8086
Database: testing

## setup rtl_433
_note to self: This section should move to another location as this a source of time series data but not the focus of the time stack._

Install [rtl_433](https://github.com/merbanan/rtl_433)
```
sudo su -
cd /usr/local/src
git clone https://github.com/merbanan/rtl_433
cd rtl_433/build
cmake ..
make
make install
```
Making rtl_433 autorun and output to mqtt. Adapted from [robertmarkoski](https://www.robertmarkoski.net/cb/homeassistant/) home assistant post.

create `/usr/local/bin/rtl433-to-mqtt.sh` _hint: `sudo nano`_
```
#!/bin/bash
rtl_433 -C si -F "mqtt://localhost:1883,events=rtl_433[/model][/id] -M newmodel"
```
make it executable
`sudo chmod +x /usr/local/bin/rtl433.sh`

Install supervisor to autolaunch and relaunch.
`sudo apt install supervisor`

`sudo nano /etc/supervisor/supervisord.conf`
Append the following at the end:
```
[program:rtl_433]
command=/usr/local/bin/rtl433-to-mqtt.sh
autostart=true
autorestart=true
stderr_logfile=/var/log/long.err.log
stdout_logfile=/var/log/long.out.log
```

Restart supervisor and check to see if rtl_433 is running:
`sudo systemctl restart supervisor`
`ps -Aef | grep rtl`

If it is not running check the syslog for any error messages: `tail -n 100 /var/log/syslog`.

If you have a username/password you need to specify for mqtt the syntax looks like this for the rtl433-to-mqtt.sh file:
```
rtl_433 -q -F 'mqtt://BROKER_IP_ADDRESS:1883,user=USERNAME,pass=PASSWORD,retain=1,events=HomeAssistant/rtlsdr/event[/id],states=HomeAssistant/rtlsdr/state[/id]' -M newmodel
```
_Note: This style of publishing to mqtt using rtl_433's internal mqtt publish method vs. a pipe to mosqitto_pub has a [known delay](https://github.com/merbanan/rtl_433/issues/1823)._

## set node-red

**mqtt-in node** with Topic: `rtl_433/#` outputting to a JSON node.


