
Windows + R, entrez cmd


Afficher un mot de passe wifi
```
netsh wlan show profile
netsh wlan show profile name="Bbox-346E" key=clear | findstr "clé"
```