
Windows + R, entrez cmd


Pb de connexion, en particulier
"Un ou plusieurs protocoles réseau sont absents sur cet ordinateur" 
Les entrées de Registre des sockets Windows nécessaires à la connectivité réseau sont absentes. 
```
netsh winsock reset
netsh int ip reset
```

Afficher un mot de passe wifi
```
netsh wlan show profile
netsh wlan show profile name="Bbox-346E" key=clear | findstr "clé"
```