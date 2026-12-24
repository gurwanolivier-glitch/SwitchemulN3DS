# 🎮 Switchémul

**Projet expérimental de streaming entre PC et environnement Nintendo 3DS.**

Switchémul est un projet composé de deux logiciels permettant d'expérimenter la transmission vidéo et les commandes réseau entre un ordinateur Windows et un environnement Nintendo 3DS, notamment Azahar.

## 📦 Les composants

### 🖥️ SwitchémulSERV

Le serveur fonctionne sur PC Windows.

Fonctionnalités :
- Interface web de gestion.
- Gestion du lancement d'Eden.
- Détection des jeux installés.
- Capture vidéo et encodage JPEG.
- Transmission vidéo par TCP.
- Réception des commandes par UDP.
- Gestion de la connexion du client.

### 🎮 Switchémul3DS

Client homebrew développé en C avec libctru.

Fonctionnalités prévues :
- Connexion au serveur par adresse IP.
- Configuration du serveur.
- Réception et affichage des images.
- Transmission des commandes de contrôle.

## 🛠️ Technologies utilisées

| Composant | Technologies |
|---|---|
| Serveur | Python |
| Interface | HTML / CSS |
| Réseau | TCP / UDP |
| Images | JPEG |
| Client 3DS | C / libctru |
| Émulation | Azahar / Eden |

## 🚀 Installation

### 1. Serveur PC

Installer Python 3.12, puis récupérer le projet.

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Lancer le serveur :

```bash
python server.py
```

### 2. Interface web

Ouvrir dans un navigateur :

```text
http://localhost:8080/tableau
```

### 3. Client 3DS

Compiler le projet avec devkitPro et libctru, puis lancer le homebrew dans un environnement compatible.

Configurer l'adresse IP du PC dans le client.

## 🌐 Réseau

Ports utilisés par défaut :

| Port | Protocole | Fonction |
|---|---|---|
| 5000 | TCP | Transmission vidéo |
| 5001 | UDP | Commandes |
| 8080 | TCP | Interface web |

Le PC et le client doivent pouvoir communiquer sur le même réseau.

## ⚠️ État du projet

Switchémul est un projet expérimental en développement.

La compatibilité, les performances et la stabilité peuvent varier selon le matériel et la configuration réseau.

## 🔐 Sécurité et utilisation

- Ne publiez jamais vos mots de passe ou fichiers de clés.
- N'incluez pas de jeux ou de fichiers protégés dans le dépôt.
- Utilisez uniquement vos propres fichiers et contenus obtenus légalement.
- N'exposez pas les ports du serveur directement sur Internet sans sécurisation.

N'oubliez pas de crér votre compte avec le fichier 3dsx avant de faire le serveur!!!!

Licence à définir par l'auteur du projet.

---

**Développé avec passion pour expérimenter le streaming et le développement homebrew.**
