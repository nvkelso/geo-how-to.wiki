There's a invisible directory in your home directory for storing SSH keys. Let's go there and list the contents.

`cd ~/.ssh`

`ls`

authorized_keys  known_hosts

**Looks like we don't have one defined yet. Let's make one using our email address as the key.**

`ssh-keygen -t rsa -C "name@domain.com"`

Generating public/private rsa key pair.

Enter file in which to save the key (/home/user_name/.ssh/id_rsa):       

Enter passphrase (empty for no passphrase): 

Enter same passphrase again: 

Your identification has been saved in /home/user_name/.ssh/id_rsa.

Your public key has been saved in /home/user_name/.ssh/id_rsa.pub.

The key fingerprint is:
gibersih name@domain.com

The key's randomart image is:
+--[ RSA 2048]----+
| giberish        |
+-----------------+

`ls`

authorized_keys  id_rsa  id_rsa.pub  known_hosts

`pico id_rsa.pub`

SSH Tunnels
--

`*ssh -gvN -L 5432:localhost:5432 brillo.stamen*

OpenSSH_5.6p1, OpenSSL 0.9.8r 8 Feb 2011

debug1: Reading configuration data /Users/nvkelso/.ssh/config

debug1: Applying options for brillo.stamen

debug1: Reading configuration data /etc/ssh_config

> debug1: Applying options for *
debug1: Connecting to brillo.stamen [192.168.1.5] port 22.
debug1: Connection established.
debug1: identity file /Users/nvkelso/.ssh/id_rsa type 1
debug1: identity file /Users/nvkelso/.ssh/id_rsa-cert type -1
debug1: identity file /Users/nvkelso/.ssh/id_dsa type 2
debug1: identity file /Users/nvkelso/.ssh/id_dsa-cert type -1
debug1: Remote protocol version 2.0, remote software version OpenSSH_5.3p1 Debian-3ubuntu7
debug1: match: OpenSSH_5.3p1 Debian-3ubuntu7 pat OpenSSH*
debug1: Enabling compatibility mode for protocol 2.0
debug1: Local version string SSH-2.0-OpenSSH_5.6
debug1: SSH2_MSG_KEXINIT sent
debug1: SSH2_MSG_KEXINIT received
debug1: kex: server->client aes128-ctr hmac-md5 none
debug1: kex: client->server aes128-ctr hmac-md5 none
debug1: SSH2_MSG_KEX_DH_GEX_REQUEST(1024<1024<8192) sent
debug1: expecting SSH2_MSG_KEX_DH_GEX_GROUP
debug1: SSH2_MSG_KEX_DH_GEX_INIT sent
debug1: expecting SSH2_MSG_KEX_DH_GEX_REPLY
debug1: Host 'brillo.stamen' is known and matches the RSA host key.
debug1: Found key in /Users/nvkelso/.ssh/known_hosts:12
debug1: ssh_rsa_verify: signature correct
debug1: SSH2_MSG_NEWKEYS sent
debug1: expecting SSH2_MSG_NEWKEYS
debug1: SSH2_MSG_NEWKEYS received
debug1: Roaming not allowed by server
debug1: SSH2_MSG_SERVICE_REQUEST sent
debug1: SSH2_MSG_SERVICE_ACCEPT received
debug1: Authentications that can continue: publickey,password
debug1: Next authentication method: publickey
debug1: Offering RSA public key: /Users/nvkelso/.ssh/id_rsa
debug1: Authentications that can continue: publickey,password
debug1: Offering DSA public key: /Users/nvkelso/.ssh/id_dsa
debug1: Authentications that can continue: publickey,password
debug1: Next authentication method: password
*nate@brillo.stamen's password:*
debug1: Authentication succeeded (password).
Authenticated to brillo.stamen ([192.168.1.5]:22).
debug1: Local connections to *:5432 forwarded to remote address localhost:5432
debug1: Local forwarding listening on 0.0.0.0 port 5432.
debug1: channel 0: new [port listener]
> debug1: Local forwarding listening on :: port 5432.
> debug1: channel 1: new [port listener]
> debug1: Requesting no-more-sessions@openssh.com
> debug1: Entering interactive session.
> debug1: Connection to port 5432 forwarding to localhost port 5432 requested.
> debug1: channel 2: new [direct-tcpip]`