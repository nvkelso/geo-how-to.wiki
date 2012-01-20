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
7f:db:8f:c6:a1:0a:a4:13:c5:bc:00:80:44:0d:9c:a5 nvkelso@gmail.com

The key's randomart image is:
+--[ RSA 2048]----+
|+=*o.            |
|.o.. . o         |
| E    . +        |
|       o .       |
|      . S        |
|       + .    .  |
|      o . . .o . |
|       . . ..oo. |
|          ....o..|
+-----------------+

`ls`

authorized_keys  id_rsa  id_rsa.pub  known_hosts

`pico id_rsa.pub`