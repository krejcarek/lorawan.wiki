lorawan

[link](<mxfile host="app.diagrams.net" modified="2022-02-09T14:04:44.819Z" agent="5.0 (Windows)" etag="F-eLFg_79icHwnfs3KP8" version="16.5.4" type="github"><diagram id="_ChgFXxC5_TCmCCFpOYv" name="Page-1">5Zldc5s4FIZ/jWfSi+zw6Y9Lf6RJZ9xONva06aVsBGgrEBEiwf31e4SEAQun27RZx9Mro1evhPScIyHwwJ0n5TVHWfyRBZgOHCsoB+5i4Di279vwI5WdUsbeWAkRJ4E2NcKKfMdatLRakADnHaNgjAqSdcUtS1O8FR0Ncc6euraQ0e5dMxRhQ1htETXVLyQQsZ6FM2r0G0yiuL6zPZyomgTVZj2TPEYBe2pJ7tXAnXPGhLpKyjmmEl7NRbV7f6R2PzCOU/FfGjzdLj7P0893D9+ysvh0fUlvrN2lr3p5RLTQE14yTmBIashiV3N4xFwQwDKlJEpBEiwbuDOkSxSHMIZZnqEtSaO1rFuMG2FZVS+cRrnTyOxKi1Emb7MtNlgWVRJABrizgHCIKmHyJjkrJNJZyFKx0iPzoByLhEo/XOrZwFhxeRSTvYcPWYtZggXfgUU3cC0dL52wvqMZPTXhd3ztiduh97QR6ZSL9n03UYELHZifCJJtBGkOpLaqZQpLDn7u/9yI+d2A7beOVsDcvoA5nvVKAXOMgF3frowA1RATFhRSOxKbOhRWy7EFNJiD0B/k3wDVoOqbVG2rh6r/WlDtsUEQB7BX6yLjImYRSxG9atQZZ0UaYNmtxNd4lqzKeJmB/2AhdvrBgwrBuvmJSyLudXN5/bV1vSjbBQnK9nXpFnMC05YxUo4UENy3C1/bhaanqtR0JYuHfSkMcu7PxxZQsYJv8TNMXf1ERTzC4hnfsD9XOKZIkMfuOPoCXzWdco52LUPGSCryVs+3Ujiegu7hA+7A7w9/ze9Nnvc7v+j3x/7BIlBEmiWxR/vyVeL2PNDv0Jfpp/Peflzv1NuPZ4D9yKrHHEDFac74eQEevTW+w+OJC1VuOYV5b+AVAXa9RsgxBwot4byC4Nped4cYnToKIzPL/16vz4uq51pvjOrYoLrSiWtdTBP0vdpFrubSsyRpUb4zgP8xh3nX9zvBG/Wc5r2hbwbPc14repOenT9/KIiAs2Kz86h1Ym04+3bOO9K4u3ZGpz/2Wwb+NaY44ig8W8qe16U8PvnT1za/MXxIaUiLcjE7W8z+wYNg0rOX/M+Ye74MQCKjFJ0t5OEBZAB6csrmSxDgpRJV1iE7fCjk19dZAu+/BKhModbKyoGjXrMtpV9WrGSd16oDYuJSY5Z1mvS+T7iK9G91Z1ILS8ZRLcL0yKFxww2lFj7IW4Roi1vtN4du0LJDLZZHjbz+uF4P0T4+2hdxUum4B2X2Lb0hwTSwlW29y3DftPc+x/S98elBBscssC/kkN/9eJbK7lwoz1y7exp2p/2S0yEDV0irfyBCIheUOsnp056jy+9RQqhcyjeYPmLZ628/4nkT56/uIa/34+Kk9xv7z+8ZUGz+ZFGfWZq/qtyrfwE=</diagram></mxfile>)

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

test:18.206.59.38:3000

---------------InfluxDb https://techviewleo.com/how-to-install-influxdb-on-amazon-linux/

`cat <<EOF | sudo tee /etc/yum.repos.d/influxdb.repo [influxdb] name = InfluxDB Repository - RHEL 7 baseurl = https://repos.influxdata.com/rhel/7/x86_64/stable enabled = 1 gpgcheck = 1 gpgkey = https://repos.influxdata.com/influxdb.key EOF`

`sudo yum install influxdb`

`sudo systemctl start influxdb`

`sudo systemctl enable influxdb`

---------------set up database https://aws.amazon.com/blogs/iot/influxdb-and-grafana-with-aws-iot-to-visualize-time-series-data/

`influx create database tracker create user awsblog with password 'awsblog'`

-----------------Telegraf https://community.influxdata.com/t/send-sensor-data-to-influxdb-deployed-on-aws-via-mqtt/15393/2 

`sudo yum install telegraf `

`sudo systemctl start telegraf`

`sudo systemctl enable telegraf`

`sudo nano /etc/telegraf/telegraf.conf`

[[outputs.influxdb]] urls = ["http://127.0.0.1:8086"]

database = "tracker" username = "awsblog" password = "awsblog"

[[outputs.file]] files = ["stdout", "/tmp/metrics.out"]

[[inputs.mqtt_consumer]] servers = ["tcp://127.0.0.1:1883"]

topics = ["tracker", "tracker/#",]

username = "loriot" password = "loriot"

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