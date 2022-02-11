lorawan

[draw.io](https://app.diagrams.net/#Hkrejcarek%2Florawan%2Fmain%2FLora.drawio)

EC2 setup:

---------------Grafana https://www.radishlogic.com/aws/ec2/how-to-install-grafana-on-ec2-amazon-linux-2/

`sudo yum update -y`

`sudo nano /etc/yum.repos.d/grafana.repo`

[grafana] name=grafana baseurl=https://packages.grafana.com/oss/rpm repo_gpgcheck=1 enabled=1 gpgcheck=1 gpgkey=https://packages.grafana.com/gpg.key sslverify=1 sslcacert=/etc/pki/tls/certs/ca-bundle.crt

`sudo yum install grafana`

`sudo systemctl daemon-reload`

`sudo systemctl start grafana-server`

`sudo systemctl status grafana-server`

`sudo systemctl enable grafana-server.service`

test: http://vitorlasbalaton.hu:3000

https://grafana.com/docs/grafana/latest/auth/grafana/#anonymous-authentication

---------------InfluxDb https://techviewleo.com/how-to-install-influxdb-on-amazon-linux/
InfluxDB data concept: https://docs.influxdata.com/influxdb/v2.0/reference/key-concepts/data-elements/

`cat <<EOF | sudo tee /etc/yum.repos.d/influxdb.repo [influxdb] name = InfluxDB Repository - RHEL 7 baseurl = https://repos.influxdata.com/rhel/7/x86_64/stable enabled = 1 gpgcheck = 1 gpgkey = https://repos.influxdata.com/influxdb.key EOF`

`sudo yum install influxdb`

`sudo systemctl start influxdb`

`sudo systemctl enable influxdb`

---------------set up database https://aws.amazon.com/blogs/iot/influxdb-and-grafana-with-aws-iot-to-visualize-time-series-data/

`influx `

`create database tracker `

`create user awsblog with password 'awsblog'`

-----------------Telegraf https://community.influxdata.com/t/send-sensor-data-to-influxdb-deployed-on-aws-via-mqtt/15393/2 

JSON parsing: https://www.influxdata.com/blog/how-parse-json-telegraf-influxdb-cloud/
https://github.com/influxdata/telegraf/tree/master/plugins/parsers/json_v2


`sudo yum install telegraf`

`sudo systemctl start telegraf`

`sudo systemctl enable telegraf`

`sudo nano /etc/telegraf/telegraf.conf`

Telegraf config

`[[outputs.influxdb]] urls = ["http://127.0.0.1:8086"]`

`database = "tracker" username = "awsblog" password = "awsblog"`

`[[outputs.file]] files = ["stdout", "/tmp/metrics.out"]`

`[[inputs.mqtt_consumer]]`

`servers = ["tcp://127.0.0.1:1883"]`
`topics = ["tracker/#"]`
`data_format = "json_v2"`
`username = "loriot"`
`password = "loriot"`

`[[inputs.mqtt_consumer.json_v2]]`
        `timestamp_path = "ts"`
        `timestamp_format = "unix_ms"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "cmd"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "EUI"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "port"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "ackRequested"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "msgType"`
`[[inputs.mqtt_consumer.json_v2.tag]]`
        `path = "offline"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "bat"`
        `type = "float"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "seqdn"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "seqno"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "freq"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "data"`
        `type = "string"`
`[[inputs.mqtt_consumer.json_v2.field]]`
`        path = "fcnt"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "seqq"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "gweui"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "sf"`
`[[inputs.mqtt_consumer.json_v2.field]]`
        `path = "toa"`

`[[processors.starlark]]`
        `script = "/etc/telegraf/hex_to_float.star"`

hex_to_float.star File content:

`#this is a starlark script to convert a lorawan output hex string to single float variables`

`load("math.star", "math")`

`def converter(text):`

        `d4 = int(text[0:2], base=16)`
        `d3 = int(text[2:4], base=16)`
        `d2 = int(text[4:6], base=16)`
        `d1 = int(text[6:], base=16)`

        `if (d1 & 128)==128:`
                `sign=-1`
        `else:`
                `sign=1`

        `exp=(d1<<1)+(d2>>7)`
`#       mantissa=(((d2 & 127)*(2**16) + d3*(2**8) + d4))/(2**23)`
        `mantissa=(((d2 & 127)*65536 + d3*256 + d4))/8388608`

        `result=sign*(1+mantissa)*math.pow(2,(exp-127))`
        `return result`

`def apply(metric):`
        `data = metric.fields.get('data')`
        `if (type(data) != "NoneType"):`
                `metric.fields["Sensor_Lat"] = converter(data[0:8])`
                `metric.fields["Sensor_Long"] = converter(data[8:16])`
                `metric.fields["Sensor_Att"] = converter(data[16:24])`
                `metric.fields["Sensor_Course"] = converter(data[24:32])`
                `metric.fields["Sensor_Speed"] = converter(data[32:40])`
                `metric.fields["Sensor_HDOP"] = converter(data[40:48])`
                `metric.fields["Sensor_Batt"] = int(data[48:52], base=16)`

        `return metric`




-----------------Mosquitto https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-the-mosquitto-mqtt-messaging-broker-on-centos-7 https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/SSL-on-amazon-linux-2.html#ssl_test

`sudo yum -y install epel-release`

`sudo yum -y install mosquitto`

`sudo systemctl start mosquitto`

`sudo systemctl enable mosquitto`

`sudo mosquitto_passwd -c /etc/mosquitto/passwd loriot`

`nano /etc/mosquitto/mosquitto.conf`

allow_anonymous false
password_file /etc/mosquitto/passwd
/etc/mosquitto/mosquitto.conf

listener 1883 localhost
listener 8883

certfile /etc/letsencrypt/live/vitorlasbalaton.hu/cert.pem 
cafile /etc/letsencrypt/live/vitorlasbalaton.hu/chain.pem 
keyfile /etc/letsencrypt/live/vitorlasbalaton.hu/privkey.pem

`sudo nano /etc/systemd/system/multi-user.target.wants/mosquitto.service `
Look for a line that says User=mosquitto and remove it, then save and exit the file.

`sudo systemctl restart mosquitto`