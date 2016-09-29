# SSH Keys

There is an SSH client built into Levinux. It has a tool called dropbearkey which can be used to create an OpenSSH key pair, a private key and a public key, for automatically logging into Github (or Bitbucket) without a username or password. NB. Because the key is used for authentication rather than other credentials you should be careful about keeping the private part of your SSH keypair very safe.

In you home directory we need to create a new folder called ".ssh" as follows:

    $ mkdir .ssh

Now we can use dropbearkey to generate our new public-private key-pair inside the new .ssh folder:

    $ dropbearkey -t rsa -f .ssh/id_rsa

You should see output similar to the following:

    Will output 1024 bit rsa secret key to '.ssh/id_rsa'
    Generating key, this may take a while...
    Public key portion is:
    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgncsIX4Nj4NPExTaRegE3uP6Sp3Mo45POXWatldYksEl20e9jSL3Cg+kw1TSEeI5W0GEFsoB+AYxL0UmD2Be7g94kQZ4Wzx5ObRyv7cdhiaGNmn5UBD5a+ub2n5AGxEPzQCVPXEvPMqGGYien9D7u2nYRcsiP2xurD11wXElgDXCuYk= tc@box
    Fingerprint: md5 6c:00:fe:bf:b2:86:97:f4:2c:4e:de:fc:cc:cf:6a:6e

The line that we need for GitHub is the line that starts with "ssh-rsa" and ends with "tc@box". This is your 'public key'

Now log in to GitHub and go to "settings" then "SSH and GPG keys"
Click "New SSH key"
Enter a title, e.g. Levinux
Copy & paste your public key into the Key section then click the "Add SSH key" button


Now return to Levinux and create a file in ~/.ssh called wrap_ssh.sh
Edit wrap_ssh.sh to contain the following:

    #!/bin/sh
    ssh -i ~/.ssh/id_rsa $*

Now make the file executable using the following command

    $ chmod 700 wrap_ssh.sh

Edit your .profile file and add the following line:

    export GIT_SSH=~/.ssh/wrap_ssh.sh

Now tell Levinux to use the updated .profile file:

    $ source .profile

You should now be able to clone your repo from Github using the "Clone with SSH option" instead of HTTPS. This option means that you can communicate with Github without ever having to enter your credentials again.
