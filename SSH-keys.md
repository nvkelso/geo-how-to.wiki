`cd ~/.ssh`

`ls`

authorized_keys  known_hosts

`ssh-keygen -t rsa -C "nvkelso@gmail.com"`

Generating public/private rsa key pair.

Enter file in which to save the key (/home/nate/.ssh/id_rsa):       

Enter passphrase (empty for no passphrase): 

Enter same passphrase again: 

Your identification has been saved in /home/nate/.ssh/id_rsa.

Your public key has been saved in /home/nate/.ssh/id_rsa.pub.

The key fingerprint is:
gibersih nvkelso@gmail.com

The key's randomart image is:
+--[ RSA 2048]----+
| giberish        |
+-----------------+

`ls`

authorized_keys  id_rsa  id_rsa.pub  known_hosts

`pico id_rsa.pub`