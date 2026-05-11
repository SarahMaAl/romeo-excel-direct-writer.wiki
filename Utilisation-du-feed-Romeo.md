# Utilisation du feed Romeo

Cette page décrit l’utilisation du **feed Romeo** pour suivre les mesures en direct.

---

## Principe

Le feed Romeo permet d’écouter les événements envoyés par l’appareil.

Le logiciel surveille les changements d’état afin de détecter les mesures terminées et de les écrire dans Excel.

En pratique, le logiciel écoute le flux d’événements Romeo et déclenche l’écriture lorsqu’une mesure valide est détectée.

---

## Démarrer le feed

Avant de démarrer le feed, vérifier que :

1. l’adresse IP Romeo est correcte ;
2. la connexion réseau avec le Romeo est active ;
3. le classeur Excel cible est ouvert ;
4. la feuille Excel cible est sélectionnée ;
5. la cellule de départ est validée ;
6. les champs à écrire sont correctement sélectionnés.

Cliquer ensuite sur :

```text
Start feed
````

Le statut du feed passe à :

```text id="yzsmbp"
Actif
```

---

## Arrêter le feed

Pour arrêter l’écoute du feed Romeo, cliquer sur :

```text id="d90ouf"
Stop feed
```

Le statut du feed repasse à :

```text id="houmfx"
Arrêté
```

---

## Points de vigilance

Avant et pendant l’utilisation du feed, vérifier que :

* la cellule de départ est bien définie avant de démarrer une acquisition ;
* les champs sélectionnés sont corrects ;
* le classeur Excel n’est pas bloqué par une fenêtre modale ;
* Excel reste ouvert pendant l’acquisition ;
* le Romeo reste connecté au réseau ;
* le statut en bas de l’application ne signale pas d’erreur.

---

## Comportement attendu

Lorsqu’une mesure est détectée comme terminée :

1. les valeurs sélectionnées sont extraites du payload Romeo ;
2. elles sont écrites dans Excel sur la ligne courante ;
3. la ligne suivante devient automatiquement la prochaine ligne d’écriture ;
4. le statut de l’application indique que la mesure a été écrite.

---

## Capture recommandée

```markdown
![Feed Romeo actif](images/feed-romeo-actif.png)
```
