**Note**: this guide is written for Linux. Changes may occur for different platforms.

## Set up public key on remote server
1. Make your private key with <code>ssh-keygen</code>
    1. Do **not** use a passphrase. 
    2. You can save the file where you want
2. Upload the public key to the remote server with <code>cat _your-key\_rsa.pub_ | ssh remoteUserName@host.com 'cat >> .ssh/authorized_keys'</code>. Here you can read more [detailed instructions](http://www.linuxproblem.org/art_9.html).
    1. You may have to log in to the remote server and use <code>chmod 700 .ssh</code>.

## Set up your config

```
directory=/remote/folder/path/to/img/
server=host.com
port=22
user=remoteUserName
privateKey=your-key_rsa
httpServer=http://www.public.host.com/path/to/img
```

_privateKey_ is not mandatory. You can use <code>password=</code> instead. If you supply both, privateKey will be used. Storing passwords in cleartext is not a good idea, so you should use private keys.