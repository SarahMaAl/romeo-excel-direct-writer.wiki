# Versioning et reproductibilité

Cette page décrit les informations de version intégrées au logiciel et leur intérêt pour la reproductibilité.

---

## Fenêtre de version

En bas à droite de l’application, un bouton affiche la version courante du logiciel, par exemple :

```text
v1.1.0
````

En cliquant sur ce bouton, une fenêtre affiche les informations de traçabilité associées à la version utilisée.

Cette fenêtre permet de documenter le contexte logiciel, matériel et réseau dans lequel les acquisitions ont été réalisées.

---

## Informations affichées

La fenêtre de version contient notamment :

* le nom du fichier ;
* l’auteur ;
* la version du logiciel ;
* la date de création ;
* la date de dernière mise à jour ;
* le matériel testé ;
* le type de connexion validé ;
* le protocole réseau utilisé ;
* les conditions de validation ;
* une note de reproductibilité.

---

## Intérêt expérimental

Ces informations permettent de documenter :

* la version exacte du logiciel utilisée ;
* le contexte matériel ;
* le contexte réseau ;
* les limites de validation ;
* les conditions d’acquisition ;
* les paramètres nécessaires à la comparaison de plusieurs campagnes de mesure.

Elles contribuent à améliorer la traçabilité des acquisitions expérimentales et à faciliter la reproductibilité des résultats.

---

## Conditions de validation de la version v1.1.0

La version **v1.1.0** a été testée uniquement avec :

* **PTW Unidos Romeo TW10053** ;
* connexion par **prise Ethernet** ;
* communication réseau en **IPv4** ;
* système **Windows** ;
* **Microsoft Excel**.

Le bon fonctionnement n’est pas garanti avec un autre modèle, une autre interface de connexion ou une configuration réseau différente.

---

## Capture recommandée

```markdown
![Fenêtre de version](images/fenetre-version.png)
```
