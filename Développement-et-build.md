# Développement et build

Cette page est destinée aux personnes souhaitant modifier le code source, tester l’application depuis Python ou générer un nouvel exécutable Windows.

---

## Structure du projet

La structure recommandée du dépôt est la suivante :

```text
romeo-excel-direct-writer/
├── romeo_excel_direct_writer.py
├── README.md
├── requirements.txt
├── requirements-build.txt
├── setup_and_run.bat
├── build_exe.bat
├── .gitignore
└── LICENSE
```

---

## Rôle des principaux fichiers

| Fichier | Rôle |
|---|---|
| `romeo_excel_direct_writer.py` | Script principal de l’application |
| `README.md` | Présentation générale du projet |
| `requirements.txt` | Dépendances nécessaires pour lancer le logiciel depuis Python |
| `requirements-build.txt` | Dépendances nécessaires pour générer l’exécutable |
| `setup_and_run.bat` | Installation automatique des dépendances et lancement du logiciel |
| `build_exe.bat` | Génération de l’exécutable Windows |
| `.gitignore` | Liste des fichiers à ne pas versionner |
| `LICENSE` | Licence open source du projet |

---

## Lancer le logiciel depuis le code source

Pour lancer automatiquement l’application depuis le code source, utiliser :

```bat
setup_and_run.bat
```

Ce script :

1. crée un environnement virtuel `.venv` si nécessaire ;
2. installe les dépendances de `requirements.txt` ;
3. lance `romeo_excel_direct_writer.py`.

---

## Lancement manuel depuis Python

Depuis le dossier du projet :

```bat
py -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python romeo_excel_direct_writer.py
```

---

## Générer l’exécutable

Pour générer l’exécutable Windows, lancer :

```bat
build_exe.bat
```

Ce script :

1. crée ou réutilise l’environnement virtuel `.venv` ;
2. installe les dépendances de build ;
3. nettoie les anciens dossiers `build/` et `dist/` ;
4. lance PyInstaller ;
5. génère l’exécutable.

Le build génère le fichier suivant :

```text
dist/RomeoExcelWriter/RomeoExcelWriter.exe
```

---

## Dépendances de build

Les dépendances de build sont définies dans :

```text
requirements-build.txt
```

Ce fichier contient généralement :

```text
-r requirements.txt
pyinstaller
```

Cela permet d’installer à la fois :

- les dépendances nécessaires au fonctionnement du logiciel ;
- `pyinstaller`, nécessaire pour créer l’exécutable.

---

## Préparer une Release GitHub

Pour préparer une nouvelle Release :

1. générer l’exécutable avec `build_exe.bat` ;
2. tester l’exécutable généré ;
3. vérifier que l’interface s’ouvre correctement ;
4. vérifier que la connexion Excel fonctionne ;
5. compresser le dossier complet :

```text
dist/RomeoExcelWriter/
```

6. nommer l’archive selon la version :

```text
RomeoExcelWriter_v1.1.0_Windows.zip
```

7. attacher le ZIP à une Release GitHub.

---

## Important pour l’archive ZIP

Il faut compresser le dossier complet :

```text
dist/RomeoExcelWriter/
```

et non uniquement le fichier :

```text
RomeoExcelWriter.exe
```

L’exécutable dépend des fichiers présents dans le dossier généré, notamment le dossier `_internal/`.

---

## Fichiers à ne pas versionner

Les éléments suivants ne doivent pas être ajoutés au dépôt Git :

```text
.venv/
build/
dist/
*.spec
__pycache__/
*.zip
*.7z
*.rar
```

Ces fichiers sont générés localement et peuvent être recréés avec les scripts du projet.

---

## Commandes Git utiles

Ajouter les fichiers source :

```bat
git add .gitignore README.md requirements.txt requirements-build.txt build_exe.bat setup_and_run.bat romeo_excel_direct_writer.py
```

Créer un commit :

```bat
git commit -m "Update source code and documentation"
```

Envoyer vers GitHub :

```bat
git push
```

---

## Vérifications avant publication

Avant de publier une nouvelle version, vérifier que :

- le numéro de version est à jour dans le script ;
- le README mentionne la bonne version ;
- le Wiki est cohérent avec la version publiée ;
- l’exécutable se lance correctement ;
- le fichier ZIP contient bien le dossier complet ;
- les dossiers `build/`, `dist/` et `.venv/` ne sont pas commités ;
- la Release GitHub contient le bon fichier ZIP.