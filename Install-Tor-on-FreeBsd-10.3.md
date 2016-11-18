Install tor binary using pkg or from ports

Using pkg

% pkg install tor

From ports

% cd /usr/ports/security/tor

% make install clean

Enable tor to startup at boot

% echo 'tor_enable="yes"' >> /etc/rc.conf

Tor sample configuration file can be found here

/usr/local/etc/tor/torrc.sample

Sample torrc file will be fine for the tor client to work

% cp /usr/local/etc/tor/torrc.sample /usr/local/etc/tor/torrc

Start Tor service

% service tor start

Configure browser to use the tor service.

Preferences->Advanced->Network->Settings 
Select Manual Proxy Configuration -> Select SOCKS5 and Remote DNS 
Socks Host -> localhost port->9050


