Install openvpn server

Install using pkg or from ports.

Note : lines having color in blue are shell commands.

Using pkg :

# pkg install openvpn

From ports:

  # portsnap fetch update

# cd /usr/ports/security/openvpn

  # make -DBATCH install clean
Configure openvpn server

easy-rsa package required for generating server key and certificate should be already installed as a dependency.

# mkdir -pv /usr/local/etc/openvpn

# cp -R /usr/local/share/easy-rsa /usr/local/etc/openvpn

# cd /usr/local/etc/openvpn/easy-rsa

#chmod +x easyrsa.real

# ./easyrsa.real init-pki

Note: using Easy-RSA configuration from: ./vars

init-pki complete; you may now create a CA or requests.
Your newly created PKI dir is: /usr/local/etc/openvpn/easy-rsa/pki
Generate ca key and ca cert

Enter the pass phrase when prompted(Note it down, it's required later)

Enter the common name when prompted. I'm using myvpnserver.com.

# ./easyrsa.real build-ca

Note: using Easy-RSA configuration from: ./vars
Generating a 2048 bit RSA private key
.....................................................................................+++
.....+++
writing new private key to '/usr/local/etc/openvpn/easy-rsa/pki/private/ca.key.lnrdx7XdpI'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [Easy-RSA CA]:myvpnserver.com

CA creation complete and you may now import and sign cert requests.
Your new CA certificate file for publishing is at:
/usr/local/etc/openvpn/easy-rsa/pki/ca.crt


Generate server key and cert.

I'm using myvpnserver.com as my server name in command below.

# ./easyrsa.real  build-server-full  myvpnserver.com

Note: using Easy-RSA configuration from: ./vars
Generating a 2048 bit RSA private key
..................................................................+++
........................................+++
writing new private key to '/usr/local/etc/openvpn/easy-rsa/pki/private/myvpnserver.com.key.9vhfD0bx0c'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
Using configuration from /usr/local/etc/openvpn/easy-rsa/openssl-1.0.cnf
Enter pass phrase for /usr/local/etc/openvpn/easy-rsa/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName :ASN.1 12:'myvpnserver.com'
Certificate is to be certified until Oct 9 09:04:24 2026 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated
Generate client key and cert.

# ./easyrsa.real build-client-full client

Note: using Easy-RSA configuration from: ./vars
Generating a 2048 bit RSA private key
....+++
..........+++
writing new private key to '/usr/local/etc/openvpn/easy-rsa/pki/private/client.key.bHCQB02Hx3'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
Using configuration from /usr/local/etc/openvpn/easy-rsa/openssl-1.0.cnf
Enter pass phrase for /usr/local/etc/openvpn/easy-rsa/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName :ASN.1 12:'client'
Certificate is to be certified until Oct 9 09:23:22 2026 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated
Generate DH parameters

# ./easyrsa.real gen-dh

Note: using Easy-RSA configuration from: ./vars
Generating DH parameters, 2048 bit long safe prime, generator 2
This is going to take a long time
..................................................................................................................+......+....................+............................................................+..................................................................+...............................................+.............................................................+.........................................................................................................................................................................................+..........................+...................+..........................+........+.....................................................................................................................................+..................

DH parameters of size 2048 created at /usr/local/etc/openvpn/easy-rsa/pki/dh.pem
Configure openvpn server

Copy the sample server configuration file to /usr/local/etc/openvpn

# cp /usr/local/share/examples/openvpn/sample-config-files/server.conf /usr/local/etc/openvpn/openvpn.conf

Modify /usr/local/etc/openvpn/openvpn.conf  file.

#port on which openvpn server runs on.Using the default port

port 1194

# TCP or UDP server? (I'm using UDP)

proto udp

#modify lines starting with ca cert key and dh to point to the correct paths on server

ca easy-rsa/pki/ca.crt
cert easy-rsa/pki/issued/myvpnserver.com.crt
key easy-rsa/pki/private/myvpnserver.com.key
dh easy-rsa/pki/dh.pem

# Configure server mode and supply a VPN subnet - using default subnet

server   10.8.0.0   255.255.255.0

# Push routes to the client to allow it
# to reach other private subnets behind
# the server. change according to your setup

push route "172.31.0.0 255.255.0.0"

# Select a cryptographic cipher.

cipher DES-EDE3-CBC # Triple-DES

# Enable compression

comp-lzo

#User/group permission for running openvpn daemon

user nobody
group nobody

Get the /usr/local/etc/openvpn.conf openvpn-conf
Enable IP forwarding and enable openvpn to start at boot

Enable ip forwarding

# sysctl net.inet.ip.forwarding=1

Create /etc/pf.conf file with following.

#change vpnclients network according your openvpn server configuration.I'm using the default network.

vpnclients = "10.8.0.0/24"
#put your wan interface here
wanint = "xn0"
vpnint = "tun0"
udp_services = "{ openvpn} "
icmptypes = "{echoreq, unreach}"

set skip on lo
nat on $wanint inet from $vpnclients to any -> $wanint

block in

#allow traffic to openvpn port

pass in on $wanint proto udp from any to $wanint port $udp_services

pass out quick
pass in on $vpnint from any to any
pass in inet proto icmp all icmp-type $icmptypes

Add the following to /etc/rc.conf.  This will enable IP forwarding,firewall and openvpn to start at boot.

#firewall_enable will enable IP forwarding at boot

gateway_enable="YES"
openvpn_enable="YES"
pf_enable="YES"
pf_rules="/etc/pf.conf"

Enable pf  and load pf rules  without rebooting the system.

Load pf module or you might get /dev/pf device not found error.

#kldload pf

Enable pf rules

#pfctl -ef /etc/pf.conf


Before starting openvpn

#cd /usr/local/etc/openvpn/easy-rsa/pki/private

Remove password from myvpnserver.com.key,or openvpn will ask for key password when starting the server.

# cp -v myvpnserver.com.key myvpnserver.com.key.withpass
myvpnserver.com.key -> myvpnserver.com.key.withpass
# openssl rsa -in myvpnserver.com.key.withpass -out myvpnserver.com.key
Enter pass phrase for myvpnserver.com.key.withpass:
writing RSA key

# service openvpn start
Starting openvpn.

check openvpn is running

# ps aux | grep -i vpn
nobody 14002 0.0 0.4 12712 4552 - Ss 7:22PM 0:00.01 /usr/local/sbin/openvpn --cd /usr/local/etc/openvpn --daemon openvpn --config
Configure openvpn client

#mkdir  client

#cd client

create client.ovpn file with following

client
dev tun
proto udp

#change myvpnserver.com to your server name or IP address

remote myvpnserver.com  1194
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
cert client.crt
key client.key
remote-cert-tls server
cipher DES-EDE3-CBC
comp-lzo
verb 3

Download following files to client directory

/usr/local/etc/openvpn/easy-rsa/pki/issued/client.crt

/usr/local/etc/openvpn/easy-rsa/pki/private/client.key

/usr/local/etc/openvpn/easy-rsa/pki/ca.crt

You will be having the following files in client directory

# ls -l
total 20
-rw-------  1 root  root  1188 Oct 11 19:40 ca.crt
-rw-------  1 root  root  4380 Oct 11 19:39 client.crt
-rw-------  1 root  root  1834 Oct 11 19:40 client.key
-rw-r--r--  1 root  root  182 Oct 11 19:40 client.ovpn

Start openvpn client,enter the client.key password when prompted(use the password that you added when generating client.key file earlier)

# openvpn --config client.ovpn
Tue Oct 11 19:44:41 2016 OpenVPN 2.3.10 i386-portbld-freebsd10.3 [SSL (OpenSSL)] [LZO] [MH] [IPv6] built on Oct  8 2016
Tue Oct 11 19:44:41 2016 library versions: OpenSSL 1.0.1s-freebsd  1 Mar 2016, LZO 2.09
Enter Private Key Password:

Same procedure should work with other openvpn clients as well,i've got this working with  openvpn clients on Android and FreeBsd.