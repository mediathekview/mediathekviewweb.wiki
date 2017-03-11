### Simple way

Install [pm2](https://github.com/Unitech/pm2).
Follow their very [simple guide](https://github.com/Unitech/pm2#startup-script-generation).


### DIY
See https://github.com/ether/etherpad-lite/wiki/How-to-deploy-Etherpad-Lite-as-a-service ''mutatis mutandis'':
please adapt its content according to your system configuration.

=== Debian 9 ===
The following assumes your code is in <tt>/srv/mediathekviewweb</tt> .

Add a systemuser <tt>mediathekviewweb</tt>, and make the home owned by this user:
<pre>
sudo adduser --system --home=/srv/mediathekviewweb --group mediathekviewweb
sudo chown -R mediathekviewweb:mediathekviewweb /srv/mediathekviewweb
</pre>

Add a file <tt>/etc/systemd/system/mediathekviewweb.service</tt> with the content

<pre>
[Unit]
Description=MediathekViewWeb
After=syslog.target network.target

[Service]
Type=simple
User=mediathekviewweb
Group=mediathekviewweb
ExecStart=/srv/mediathekviewweb/bin/run.sh

[Install]
WantedBy=multi-user.target
</pre>

Having this set up, and issue #43 / pull-request #47 installed, you can now start MediathekViewWeb service with
<pre>
sudo systemctl start mediathekviewweb
</pre>
or stop it using
<pre>
sudo systemctl stop mediathekviewweb
</pre>

Usually you want to start it automatically on boot. Then run once
<pre>
sudo systemctl enable mediathekviewweb
</pre>
