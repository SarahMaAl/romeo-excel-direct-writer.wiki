# Erreurs fréquentes

Cette page regroupe les erreurs courantes et les solutions possibles lors de l’utilisation de **Romeo Excel Direct Writer**.

---

## `customtkinter n'est pas installé`

### Cause possible

Le code source Python est lancé sans que les dépendances soient installées.

Cette erreur peut également apparaître si l’exécutable Windows a été généré sans embarquer correctement **CustomTkinter**.

### Solutions

- en mode source Python : lancer `setup_and_run.bat` ;
- en mode exécutable : télécharger la dernière Release disponible ;
- en mode build : régénérer l’exécutable avec `build_exe.bat`.

---

## `pywin32 non installé`

### Cause possible

Le module de communication avec Microsoft Excel n’est pas installé.

`pywin32` est nécessaire pour permettre au logiciel de communiquer avec Excel via COM.

### Solution

Lancer :

```bat
pip install pywin32
````

Ou utiliser le script d’installation automatique :

```text id="k3qh40"
setup_and_run.bat
```

---

## `Aucun classeur sélectionné`

### Causes possibles

* Excel n’est pas ouvert ;
* aucun classeur n’est ouvert ;
* les classeurs ouverts n’ont pas été rafraîchis dans l’application ;
* une fenêtre modale Excel bloque l’accès aux classeurs.

### Solution

1. ouvrir Microsoft Excel ;
2. ouvrir un classeur ;
3. vérifier qu’aucune fenêtre Excel ne bloque l’interface ;
4. cliquer sur **Rafraîchir classeurs ouverts** dans Romeo Excel Direct Writer ;
5. sélectionner le classeur et la feuille cible.

---

## `Aucune feuille sélectionnée`

### Cause possible

Aucune feuille Excel cible n’a été sélectionnée dans l’application.

### Solution

1. sélectionner un classeur dans la liste ;
2. vérifier que la liste des feuilles est correctement chargée ;
3. sélectionner la feuille cible.

---

## `Sélectionne une cellule de départ`

### Cause possible

Aucune cellule de départ n’a été validée avant l’écriture.

### Solution

Deux options sont possibles :

* utiliser **Prendre cellule active Excel** ;
* ou saisir une cellule manuelle puis cliquer sur **Valider cellule manuelle**.

Exemple de cellule valide :

```text id="wzl0oo"
A1
```

---

## `Aucun champ sélectionné`

### Cause possible

Aucun champ Romeo n’a été sélectionné dans la zone **Paramètres Romeo**.

### Solution

Sélectionner au moins un champ à écrire.

Il est aussi possible d’utiliser le bouton :

```text id="f2768w"
Mesure seule
```

pour sélectionner automatiquement la valeur principale de dose.

---

## Problème de connexion au Romeo

### Causes possibles

* mauvaise adresse IP ;
* câble Ethernet non connecté ;
* mauvaise interface réseau ;
* configuration IPv4 incorrecte ;
* pare-feu bloquant la communication ;
* Romeo non accessible ;
* Romeo éteint ou non prêt ;
* timeout trop court.

### Solutions

* vérifier l’adresse IP affichée sur le Romeo ;
* vérifier la configuration IPv4 de l’ordinateur ;
* tester la communication réseau ;
* vérifier le raccordement Ethernet ;
* augmenter temporairement le timeout ;
* réessayer avec le bouton **Tester connexion**.

---

## Le feed ne démarre pas

### Causes possibles

* l’adresse IP Romeo est incorrecte ;
* le Romeo n’est pas accessible sur le réseau ;
* l’endpoint de feed ne répond pas ;
* la connexion réseau est instable.

### Solutions

1. vérifier l’adresse IP ;
2. tester d’abord la connexion avec **Tester connexion** ;
3. vérifier le raccordement Ethernet ;
4. arrêter puis relancer le feed ;
5. redémarrer l’application si nécessaire.

---

## L’écriture dans Excel ne se fait pas

### Causes possibles

* aucun classeur Excel n’est ouvert ;
* aucun classeur ou aucune feuille n’est sélectionné ;
* aucune cellule de départ n’est définie ;
* Excel affiche une fenêtre bloquante ;
* les champs Romeo ne sont pas sélectionnés ;
* Excel n’autorise pas l’écriture dans le fichier.

### Solutions

* ouvrir Excel et le classeur cible ;
* cliquer sur **Rafraîchir classeurs ouverts** ;
* sélectionner le classeur et la feuille ;
* valider une cellule de départ ;
* sélectionner au moins un champ Romeo ;
* vérifier que le fichier Excel n’est pas en lecture seule ;
* vérifier qu’aucune boîte de dialogue Excel n’est ouverte.

---

## Les valeurs sont écrites au mauvais endroit

### Causes possibles

* mauvaise cellule de départ ;
* mauvaise feuille sélectionnée ;
* mauvaise direction d’écriture ;
* ligne courante déjà avancée après une écriture précédente.

### Solutions

1. vérifier le classeur sélectionné ;
2. vérifier la feuille sélectionnée ;
3. reprendre la cellule active Excel avec **Prendre cellule active Excel** ;
4. vérifier la direction : **Vers la droite** ou **Vers la gauche** ;
5. relancer l’écriture sur une copie de test si nécessaire.

---

## Des cellules existantes ont été remplacées

### Cause possible

Le logiciel écrit directement dans les cellules ciblées.

Si une cellule contient déjà une valeur, elle est remplacée.

### Recommandation

* travailler sur une copie du fichier Excel ;
* vérifier la cellule de départ avant chaque série de mesures ;
* utiliser une zone vide du classeur ;
* sauvegarder régulièrement le fichier Excel.

---

## L’exécutable ne se lance pas

### Causes possibles

* archive ZIP incomplètement extraite ;
* seul le fichier `.exe` a été déplacé ;
* antivirus ou sécurité Windows bloque l’exécution ;
* exécutable généré avec une dépendance manquante.

### Solutions

1. extraire complètement l’archive ZIP ;
2. conserver le dossier complet `RomeoExcelWriter/` ;
3. lancer `RomeoExcelWriter.exe` depuis ce dossier ;
4. vérifier que le dossier `_internal/` est présent ;
5. télécharger à nouveau la Release si nécessaire.

---

## À documenter en cas de problème persistant

En cas d’erreur persistante, noter :

* la version du logiciel ;
* le message d’erreur exact ;
* l’adresse IP utilisée ;
* la configuration réseau ;
* le modèle du Romeo ;
* la version de Windows ;
* la version de Microsoft Excel ;
* les étapes ayant conduit à l’erreur.

Ces informations facilitent l’analyse et la reproductibilité du problème.
