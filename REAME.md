## samba
```
sudo apt install samba
sudo nano /etc/samba/smb.conf
```

add
```
[share]
   path = /home/patrick/{folder}
   browseable = yes
   read only = no
```

then
```
sudo systemctl restart smbd
```

then
```
sudo smbpasswd -a patty
```
