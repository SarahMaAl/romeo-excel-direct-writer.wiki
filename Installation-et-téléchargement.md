
# Installation et téléchargement

Cette page décrit les deux méthodes d’utilisation de **Romeo Excel Direct Writer** :

1. utilisation de l’exécutable Windows ;
2. utilisation depuis le code source Python.

---

## Méthode recommandée : exécutable Windows

Pour les utilisateurs qui souhaitent simplement utiliser le logiciel, il est recommandé de télécharger l’exécutable Windows depuis la section **Releases** du dépôt GitHub.

Télécharger l’archive :

```text
RomeoExcelWriter_v1.1.0_Windows.zip
````

Puis :

1. décompresser l’archive ;
2. ouvrir le dossier extrait ;
3. lancer le fichier :

```text
RomeoExcelWriter.exe
```

---

## Structure attendue après extraction

Après extraction, le dossier doit ressembler à ceci :

```text
RomeoExcelWriter/
├── RomeoExcelWriter.exe
├── _internal/
└── autres fichiers nécessaires
```

> **Important**
> Ne pas déplacer uniquement le fichier `.exe`. Il faut conserver tout le dossier extrait.

---

## Utilisation depuis le code source Python

Cette méthode est destinée aux personnes souhaitant modifier, tester ou développer le logiciel.

### Prérequis

* Windows ;
* Python 3 ;
* Microsoft Excel ;
* accès réseau au Romeo ;
* dépôt Git cloné ou téléchargé.

### Installation automatique

Depuis le dossier du projet, lancer :

```text
setup_and_run.bat
```

Ce fichier :

1. crée un environnement virtuel `.venv` si nécessaire ;
2. installe les dépendances listées dans `requirements.txt` ;
3. lance le logiciel.

---

## Installation manuelle

Depuis le dossier du projet :

```bat
py -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python romeo_excel_direct_writer.py
```

---

## Dépendances Python

Les dépendances principales sont :

* `customtkinter` ;
* `requests` ;
* `urllib3` ;
* `pywin32`.

`pywin32` est nécessaire pour communiquer avec Microsoft Excel via COM.


