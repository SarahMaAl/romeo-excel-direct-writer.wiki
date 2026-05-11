# Utilisation de l’interface

Cette page présente les principales zones de l’interface graphique de **Romeo Excel Direct Writer**.

---

## Vue générale

L’interface est organisée en plusieurs blocs :

1. **Connexion Romeo** ;
2. **Excel** ;
3. **Cellule de départ** ;
4. **Écriture** ;
5. **Paramètres Romeo** ;
6. **Bandeau de statut et version**.

```markdown
![Vue générale de l’interface](images/vue-generale-interface.png)
````

---

## Bloc Connexion Romeo

Ce bloc permet de :

* saisir l’adresse IP du Romeo ;
* définir le timeout ;
* tester la connexion ;
* démarrer ou arrêter le feed ;
* mémoriser l’adresse IP par défaut.

```markdown id="uz22w7"
![Bloc Connexion Romeo](images/bloc-connexion-romeo.png)
```

---

## Bloc Excel

Ce bloc permet de :

* détecter les classeurs Excel ouverts ;
* sélectionner le classeur cible ;
* sélectionner la feuille cible.

```markdown id="t2vkw4"
![Bloc Excel](images/bloc-excel.png)
```

---

## Bloc Cellule de départ

Ce bloc permet de :

* récupérer la cellule active depuis Excel ;
* saisir une cellule manuellement ;
* choisir la direction d’écriture.

```markdown id="2xj6tj"
![Bloc cellule de départ](images/bloc-cellule-depart.png)
```

---

## Bloc Écriture

Ce bloc permet de lancer l’écriture manuelle d’une mesure ponctuelle dans Excel.

Il rappelle également que les cellules existantes peuvent être écrasées lors de l’écriture.

```markdown id="z0z6or"
![Bloc écriture](images/bloc-ecriture.png)
```

---

## Bloc Paramètres Romeo

Ce bloc permet de sélectionner les champs qui seront écrits dans Excel.

Les champs sélectionnés sont écrits dans l’ordre affiché dans l’interface.

```markdown id="vwkg9j"
![Bloc paramètres Romeo](images/bloc-parametres-romeo.png)
```

---

## Bandeau de statut et version

Le bandeau inférieur affiche :

* l’état courant de l’application ;
* les messages de succès ou d’erreur ;
* un rappel indiquant que les cellules existantes peuvent être écrasées ;
* le bouton de version, par exemple `v1.1.0`.

Le bouton de version ouvre une fenêtre contenant les informations de traçabilité et de reproductibilité.

```markdown id="qpxxy6"
![Bandeau de statut et version](images/bandeau-statut-version.png)
```
