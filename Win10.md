
Windows + R, entrez cmd

```
netsh wlan show profile
netsh wlan show profile name="Bbox-346E" key=clear | findstr "clé"
```