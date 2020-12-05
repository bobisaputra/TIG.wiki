**Step 1 - Install InfluxDB**

`sudo curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -`

`source /etc/lsb-release`
`echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list`

`sudo apt update`
`sudo apt install influxdb -y`

`sudo systemctl start influxdb`
`sudo systemctl enable influxdb`

**Step 2 - Create InfluxDB Database and User**

`influx`

`create database telegraf`
`create user telegraf with password 'myPassword'`


**Step 3 - Install Telegraf Agent**

`sudo apt install telegraf -y`
`sudo systemctl start telegraf`
`sudo systemctl enable telegraf`

`sudo systemctl status telegraf`

**Step 4 - Configure Telegraf**

`cd /etc/telegraf/`
`mv telegraf.conf telegraf.conf.default`

`nano vim telegraf.conf`

#paste below config

`# Global Agent Configuration`
`[agent]`
  `hostname = "hakase-tig"`
  `flush_interval = "15s"`
  `interval = "15s"`


`# Input Plugins`
`[[inputs.cpu]]`
    `percpu = true`
    `totalcpu = true`
    `collect_cpu_time = false`
    `report_active = false`
`[[inputs.disk]]`
    `ignore_fs = ["tmpfs", "devtmpfs", "devfs"]`
`[[inputs.io]]`
`[[inputs.mem]]`
`[[inputs.net]]`
`[[inputs.system]]`
`[[inputs.swap]]`
`[[inputs.netstat]]`
`[[inputs.processes]]`
`[[inputs.kernel]]`

`# Output Plugin InfluxDB`
`[[outputs.influxdb]]`
  `database = "telegraf"`
  `urls = [ "http://127.0.0.1:8086" ]`
  `username = "telegraf"`
  `password = "myPassword"`

`telegraf config -input-filter cpu:mem:disk:swap:system -output-filter influxdb > telegraf.conf`
`sudo systemctl restart telegraf`


**Step 6 - Install Grafana**
`sudo apt-get install -y apt-transport-https`
`sudo apt-get install -y software-properties-common wget`
`wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -`

`echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list`

`sudo apt-get update`
`sudo apt-get install grafana`
`sudo systemctl daemon-reload`
`sudo systemctl start grafana-server`
`sudo systemctl status grafana-server`
`sudo systemctl enable grafana-server.service`
`sudo service grafana-server start`
`sudo service grafana-server status`


**Step 7 - Setup Grafana Data Source**

browse to http://localhost:3000/

Login with the default user 'admin' and password 'admin'.

And you will be redirected to the default Grafana Dashboard.

Click the 'Add data source' button to add the influxdb data source.
Type details about the influxdb server configurations.

Name: influxdb
Type: influxdb
URL: http://localhost:8086/

Scroll to the bottom page and type details of influxdb database settings.

Database: telegraf
User: telegraf
Password: 'myPassword'

Click the 'Save and Test' button and make sure you get the 'Data source is working' result.

The InfluxDB data source has been added to the Grafana server.

**Step 8 - Setup Grafana Dashboard**

To import the grafana dashboard, click on the '+' menu on the left panel and click 'Import'.

Now open the sample Grafana dashboard from URL 'https://grafana.com/dashboards/5955' and click the 'Copy the ID to Clipboard' button.

Paste the dashboard id.

And you will be redirected automatically to the dashboard setup.

On the options section, click the InfluxDB and choose your influxdb server, then click 'Import' button.


