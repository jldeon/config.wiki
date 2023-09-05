
Often developers will need to edit files that are stored on a Linux machine,
but wish to do the actual editing on a Windows device.  

Linux systems are often behind firewalls and/or restrict running processes so
that there are few options for inbound communications.  It's fairly common to 
have a remote machine that only supports SSH, for example.

Windows doesn't natively support SSH for mounting drives, and so this can make
the process of editing remote files on Linux a pain.

Before we begin, it's a good idea to set up SSH key-based authentication.  You
should have a keypair and an agent running on Windows.

# Prerequisites

## SSH Keypair

You might have a keypair already.  For instance, if you upload code to a remote
git instance, you likely have a keypair.  Typically it's stored in your user
home directory's `.ssh` folder.  For instance, `C:\Users\<username>\.ssh`.

If you don't have one already, you can generate a new one with:

```
ssh-keygen -t ed25519
```

Make sure you pick a good passphrase.  You will have to type this occasionally,
and you will want to remember it easily.  Still, it shouldn't be so simple that
it could be guessed easily.  

You can then add this key (or your existing key) to the Windows ssh agent with:

````
# By default the ssh-agent service is disabled. Configure it to start automatically.
# Make sure you're running as an Administrator.
Get-Service ssh-agent | Set-Service -StartupType Automatic

# Start the service
Start-Service ssh-agent

# This should return a status of Running
Get-Service ssh-agent

# Now load your key files into ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

If you want to set up another system so that you can log into it without a 
password, you can then use:

```
ssh-copy-id <REMOTE_USER>@<REMOTE_HOST>
```

Then you can log in via `ssh` or `scp` without using a password.

## SSH Port Forwarding

There are a lot of things you can do via SSH port forwarding.  Usually a firewall
will block you from accessing other ports/services on the remote Linux server,
and there are security risks why you wouldn't want certain services accessible
from anywhere on the internet.  

However, using SSH port forwarding, you can access services running on the remote
server via the SSH connection you are using for terminal access.

You can set up remote forwarding via the ssh command line with:

`ssh -L $LOCAL_PORT:$REMOTE_IP:$REMOTE_PORT`

Or via the `~/.ssh/config` file in a `Host` directive with `LocalForward`.


# Remote Editing Option A: Pick an editor that supports SSH

Many editors can be run over SSH - ie, text-based editors are easy to use via
SSH.  It's a good idea to feel comfortable in at least `vi`/`vim` - knowing how to
make a few quick edits to a remote file without doing any sort of setup besides logging
into the server can save a lot of time.  

Many people like to have a Windows-based editor though.  Some of these editors 
support SSH or have SSH plugins.  One of the more popular is 
[VSCode](https://code.visualstudio.com/).  There are docs for 
[setting up ssh](https://code.visualstudio.com/docs/remote/ssh) from Microsoft.

Your favorite editor may have native SSH support; a quick Google search will 
probably uncover some options.  

# Option B: SSHFS On Windows

There are a few implementations of SSHFS on Windows.  With one of these installed,
you can mount Linux filesystems via SSH as if they are Windows filesystems.

There are instructions for SSHFS-WIN here: https://github.com/winfsp/sshfs-win

The downside to this is that a lot of the SSHFS implementations on Windows aren't
super stable, and they tend to have issues when the network connections are 
interrupted.  

# Option C: GUI on the Remote Machine

If you don't mind using the Linux version of your editor, you can use remote 
GUI tools to access the GUI on the remote machine.  

The upside to this is that you are modifying the files directly on the remote
machine.  However, this route is more bandwidth and latency sensitive - you're 
transferring the image of the window/screen you're using constantly, rather
than just transferring the data in the file every time you save.

## VNC

VNC is one fairly easy option.  There are many implementations; one of the better
maintained is TigerVNC.

On the server side, install `tigervncserver` via your package manager.  You can
then run it as your login user.  The specific commands for this will vary by
what distribution you are running.  

Once the server is running, you can use SSH port forwarding + 
[TigerVNC client](https://tigervnc.org/) for Windows to access it.

## X Redirection

Besides VNC, you can also run a X server on your Windows machine.

With this setup, you can run GUI applications on the Linux server side, and the app 
windows will be drawn on your Windows client.  

You'd want to start with [VcXsrv](https://sourceforge.net/projects/vcxsrv/), and
then learn the correct SSH flags to redirect X to your local Windows machine.

# Option D: Samba

Almost all Linux distributions package Samba, which is an implementation of 
Windows' file sharing server in an open source format.

The upside to Samba is that it is very stable.  On the Windows side, it's officially
supported.  On Linux, Samba is quite stable.  

The downside is that it requires you to be able to get to the SMB port on the Linux
server.  This may not be possible or advisable depending on the network.  For
instance, exposing a Samba server over the internet is a really bad idea.

Installation is distribution dependent, but typically involves installing the
`samba` package or similar.  

Once that is installed, you'll need to take a few steps to get it ready:

First, edit `/etc/samba/smb.conf` and make sure that:

In the `[global]` section towards the top, make sure the following lines are present:

```
allow insecure wide links = yes
unix extensions = no
```

... this will allow Samba to follow mounted filesystems (ie, sshfs mounts made 
from Linux)

Then scroll down in the file until you see the `[homes]` section, and make sure
it contains:

```
read only = no
follow symlinks = yes
wide links = yes
```

... this will make it so that you can create symlinks out of your home directory if you wish.

Once the file is edited and saved, make sure samba is running:

```
systemctl enable smbd
systemctl restart smbd
```

You'll also want to configure a user/password combo.  

```
smbpasswd -a <USERNAME>
```

... where `<USERNAME>` is the user whose home directory you want to have access
to from Windows.  

**Pro Tip:** having your Windows username be the same as your Linux username and 
Samba username makes life a bit easier all around.

# Option E: Linux VM + Linux SSHFS

This is a combo of Samba + SSHFS.  

The first step is to set up the most minimal Linux virtual machine on the Windows
host you can.  Hyper-V is fine, as is VirtualBox.  You can optionally use 
[WSL](https://learn.microsoft.com/en-us/windows/wsl/install) for this, depending 
on your preference.

Then set up Samba in the Linux VM.  Once that's done, in your Linux user's home
directory, create some empty folders.  Then you can use [SSHFS on Linux](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)
to mount the remote Linux server's directories.

# Option F: Samba over SSH

It's also possible to use SSH Port Forwarding + Samba running on the remote
server.  This is a little involved, but it's possible to eliminate the Linux
VM setp in the option above.  

Some decent docs are here: https://github.com/jjkeijser/cifs-over-ssh

