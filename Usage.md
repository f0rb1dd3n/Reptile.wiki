Welcome to the Reptile wiki! Here you can see the Reptile's feature usage.

## Give root to unprivileged users

To get root privileges just type: `/reptile/reptile_cmd root`

## Hide files, directories and kernel module

All files and folders that has `reptile` in the name will be hidden. You can configure this before the installation. The following commands hide/unhide files, folders, processes and the kernel module itself.

To hide: `/reptile/reptile_cmd hide`
<br>To unhide: `/reptile/reptile_cmd show`

## Hide processes

To hide processes: `/reptile/reptile_cmd hide <pid>`
<br>To unhide processes: `/reptile/reptile_cmd show <pid>`

## Hide TCP and UDP connections

Hide: `/reptile/reptile_cmd conn <IP> hide`
<br>Unhide: `/reptile/reptile_cmd conn <IP> show`

**Note: By default, TCP and UDP hiding feature are hiding all connections to an IP and 
disregarding PORT. If you really want to hide specific connections considering PORT, go to the code and see some comments in Connectoin hooks.**

## File content tampering

All content between tags will be hidden:
```
#<reptile> 
content to hide 
#</reptile>
```
You can configure these tags in installation script.

## Backdoor

See you in the Backdoor section!