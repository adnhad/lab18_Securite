# LAB 18 : FireStorm - Résolution détaillée étape par étape

Ce lab consiste à analyser une application Android nommée **FireStorm** afin de comprendre comment elle génère son mot de passe, puis de récupérer le flag final.  
La résolution repose principalement sur deux idées :

- vérifier que l'appareil Android est bien accessible avec **Frida** ;
- analyser le code Java décompilé pour retrouver la logique de génération du mot de passe.

---

## 1. Vérification de l'environnement Frida

Avant de commencer l'analyse dynamique, on vérifie que Frida peut communiquer avec l'appareil ou l'émulateur Android.

Commande utilisée :

```bash
frida-ps -U
```

![Liste des processus Android avec Frida](images/img.png)

### Commentaire

La commande `frida-ps -U` liste les processus visibles sur l'appareil Android connecté.  
Sur la capture, on voit plusieurs applications et services Android, par exemple `Calendar`, `Clock`, `Contacts`, `Google`, `YouTube`, ainsi que des processus système comme `adbd`.

Cela confirme que :

- Frida est correctement installé côté machine ;
- l'appareil ou l'émulateur est bien détecté ;
- on peut passer à l'analyse de l'application cible.

Cette étape est importante, car sans connexion Frida fonctionnelle, il serait impossible d'intercepter ou de manipuler le comportement de l'application pendant son exécution.

---

## 2. Analyse de la méthode de génération du mot de passe

Après décompilation de l'application, on identifie une méthode intéressante nommée `Password()`.

![Code de la méthode Password](images/img_1.png)

### Commentaire

La méthode `Password()` construit une chaîne à partir de plusieurs ressources Android :

```java
String string = getString(R.string.Friday_Night);
String string2 = getString(R.string.Author);
String string3 = getString(R.string.JustRandomString);
String string4 = getString(R.string.URL);
String string5 = getString(R.string.IDKMaybethepasswordpassword);
String string6 = getString(R.string.Token);
```

Ensuite, elle assemble plusieurs morceaux de ces chaînes avec `substring()` :

```java
sb.append(string.substring(5, 9));
sb.append(string4.substring(1, 6));
sb.append(string2.substring(2, 6));
sb.append(string5.substring(5, 8));
sb.append(string3);
sb.append(string6.substring(18, 26));
```

La chaîne obtenue est ensuite envoyée à :

```java
generateRandomString(String.valueOf(sb));
```

### Explication

Le mot de passe n'est donc pas écrit directement dans le code.  
Il est caché en plusieurs parties dans les ressources de l'application, puis reconstruit dynamiquement.

Pour résoudre cette partie du lab, il faut :

1. ouvrir l'APK dans un outil de décompilation comme **JADX** ;
2. trouver la méthode `Password()` ;
3. repérer les ressources utilisées dans `res/values/strings.xml` ;
4. appliquer les mêmes `substring()` que dans le code ;
5. reconstituer la chaîne finale ;
6. utiliser cette valeur pour obtenir le token.

Cette technique est classique en reverse engineering Android : le développeur essaie de masquer une valeur sensible en la découpant dans plusieurs chaînes, mais la logique reste lisible une fois l'application décompilée.

---

## 3. Récupération du flag

Après avoir reconstitué le mot de passe et lancé la validation, l'application confirme la connexion et retourne le flag.

![Flag récupéré après connexion](images/img_2.png)

### Commentaire

La capture montre que la connexion a réussi :

```text
Connexion reussie. Token obtenu.
FLAG recupere :
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$wo0rd_t0_G3t!!!_0R_!5_!t???}
```

Un token est également affiché :

```text
TK757567@pwnsec.xyz C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC
```

### Explication

Le message de succès confirme que le mot de passe reconstruit était correct.  
Le flag final du lab est donc :

```text
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$wo0rd_t0_G3t!!!_0R_!5_!t???}
```

---

## Résumé de la démarche

1. Vérifier la connexion Frida avec `frida-ps -U`.
2. Décompiler l'APK avec JADX.
3. Identifier la méthode `Password()`.
4. Comprendre la reconstruction du mot de passe avec les `substring()`.
5. Retrouver les valeurs dans les ressources Android.
6. Valider le mot de passe.
7. Récupérer le flag.

---

## Conclusion

Ce lab montre une méthode simple d'obfuscation de mot de passe dans une application Android.  
Même si la valeur sensible n'est pas stockée directement en clair, elle reste récupérable en analysant :

- le code Java décompilé ;
- les ressources de l'application ;
- la logique d'assemblage utilisée par la méthode `Password()`.

La résolution confirme l'importance de ne jamais stocker de secrets sensibles directement dans une application cliente.
