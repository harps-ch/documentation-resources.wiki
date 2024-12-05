## Creating ssh key and adding it to the ssh agent: 
You can ignore this step if you already have a ssh key on your session of the machine.

First generate the key with the follwing command : 
```
ssh-keygen -t ed25519 -C "yourmail@harps.ch"
```

ensure the ssh agent run on your machine : 
```
Get-Service -Name ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

and then add the key you juste generated to your ssh agent
```
ssh-add C:/Users/YOU/.ssh/id_ed25519
```
you should have a return like `Identity added: c:/Users/YOU/.ssh/id_ed25519 (yourmail@harps.ch)`

Then you can open the file `id_ed25519.pub` in the path `C:/Users/YOU/.ssh` any copy or send it's content to be added to `authorized_keys` or `adminstrators_authorized_keys` in the server.

## Create a SSH tunnel
Once the key is added, you can create some file in `C:/Users/YOU/.ssh`, the easyest way is to install Bitvise ssh client (https://bitvise.com/ssh-client-download).
Tab login : 
- Host : ops2.harps.ch
- Port : 2204
- Username : you
- Initial method : publickey
- Client key : OpenSSh 1 (if ssh agent was done)

Tab CS2 (click add):
| Listen Interfac | Port | Destination host | Port |
| --------------- | ---- | ---------------- | ---- |
| 127.0.0.1  | 33389 | localhost | 3389 |

You can do the equivalent by laucnhing the following command : 
´´´
ssh -L 33389:localhost:3389 -p 2004 you@ops2.harps.ch
´´´

## In Rdp Software
you can use ´localhost:33389´ as hostname

