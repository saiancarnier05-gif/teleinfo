# 📡 Téléinfo Socket - Lecture Compteur Linky

Un script Python simple pour se connecter à un module Téléinfo (TicTac, ESP32, etc.) via socket TCP et récupérer les informations du compteur Linky.

---

## 🎯 Objectif

Récupérer automatiquement le **numéro de série** du compteur (étiquette `ADCO`) en se connectant au port 2300 du module Téléinfo.

---

## 📁 Structure du projet

```
teleinfo/
├── git/
│   └── Demo_socket.py          # Script principal
└── README.md                   # Ce fichier
```

---

## 🚀 Comment utiliser

### 1. Modifier l'IP
Ouvre le fichier `git/Demo_socket.py` et change l'adresse IP :

```python
ip_serveur = "192.168.1.241"   # ← Remplace par l'IP de ton module Téléinfo
```

### 2. Lancer le script

```bash
python git/Demo_socket.py
```

Tu devrais voir apparaître quelque chose comme :

```
Connecté au serveur teleinfo
Numéro de série : 12345678901234
```

---

## 📋 Code principal

```python
import socket
import time

ip_serveur = "192.168.1.241"
port = 2300

try:
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.connect((ip_serveur, port))
        print("Connecté au serveur teleinfo")
        
        time.sleep(4)
        trames = s.recv(1024).decode('ascii', errors='ignore')
        
        lignes = trames.split("\n")
        for ligne in lignes:
            if ligne.find("ADCO") != -1:
                positionNumeroSerie = ligne.find(' ') + 1
                numeroSerie = ligne[positionNumeroSerie:-3]
                print(f"Numéro de série : {numeroSerie}")
                
except Exception as e:
    print(f"Erreur de réseau : {e}")
```

---

## 🛠 Améliorations possibles

- Lire en continu (boucle infinie)
- Récupérer toutes les données (PAPP, BASE, HCHP, etc.)
- Ajouter un timeout
- Exporter les données en JSON / MQTT / InfluxDB
- Interface web (Flask / Streamlit)

---

## 📝 Informations

- **Langage** : Python
- **Protocole** : TCP Socket
- **Port** : 2300 (standard Téléinfo WiFi)
- **Auteur** : Sxixn

---

⭐ N'hésite pas à mettre une étoile si ce projet t'aide !