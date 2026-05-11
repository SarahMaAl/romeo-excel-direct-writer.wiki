# Configuration réseau IPv4

Cette page décrit comment identifier ou configurer les paramètres IPv4 nécessaires à la communication entre l’ordinateur et le Romeo.

> **Note**  
> Cette section doit être adaptée selon la procédure locale, l’appareil utilisé et la configuration réseau du laboratoire.

---

## Principe général

**Romeo Excel Direct Writer** communique avec le Romeo via une adresse **IPv4**.

L’adresse IP saisie dans le logiciel doit correspondre à l’adresse IP accessible de l’appareil Romeo.

Exemple d’adresse utilisée pendant les tests :

```text
169.254.119.69
````

---

## Trouver l’adresse IP sur le Romeo

À compléter par la procédure exacte sur l’appareil.

Exemple de structure à documenter :

1. accéder au menu réseau de l’appareil ;
2. identifier la section Ethernet ou IPv4 ;
3. relever l’adresse IP affichée ;
4. relever éventuellement le masque de sous-réseau ;
5. reporter cette adresse dans le champ **IP Romeo** du logiciel.

### Capture recommandée

```markdown
![Adresse IP affichée sur le Romeo](images/ip-romeo-ecran.png)
```

---

## Vérifier la configuration IPv4 de l’ordinateur

À compléter selon la configuration locale.

Exemple de points à documenter :

* interface Ethernet utilisée ;
* adresse IPv4 de l’ordinateur ;
* masque de sous-réseau ;
* réseau local ou connexion directe ;
* éventuelle adresse automatique `169.254.x.x`.

### Capture recommandée

```markdown id="87dxa7"
![Paramètres IPv4 Windows](images/parametres-ipv4-windows.png)
```

---

## Test de communication

Avant d’utiliser le logiciel, il est possible de vérifier que l’ordinateur voit le Romeo.

À compléter selon les outils utilisés localement.

Exemple :

```bat id="z69n7r"
ping 169.254.119.69
```

Le test peut aussi être réalisé directement depuis le logiciel avec le bouton :

```text id="43p2g5"
Tester connexion
```

---

## Mémoriser l’adresse IP dans le logiciel

Une fois l’adresse IP correcte identifiée :

1. ouvrir **Romeo Excel Direct Writer** ;
2. saisir l’adresse IP dans le champ **IP Romeo** ;
3. cliquer sur **Mémoriser IP**.

L’adresse sera automatiquement rechargée au prochain lancement.


