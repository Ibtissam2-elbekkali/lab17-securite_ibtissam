# Analyse et modification de UnCrackable Level 3

## Informations générales

* **Réalisé par :** Ibtissam EL BEKKALI
* **Application analysée :** UnCrackable Level 3
* **Projet :** OWASP Mobile Security Testing Guide
* **Bibliothèque native analysée :** `libfoo.so`
* **Outil d’analyse :** Ghidra
* **Environnement d’exécution :** Android Emulator

> Ce laboratoire a été réalisé exclusivement dans un cadre pédagogique et autorisé, sur une application volontairement vulnérable conçue pour la formation à la sécurité mobile.

---

## 1. Objectif

L’objectif de ce laboratoire était d’analyser la bibliothèque native de l’application Android **UnCrackable Level 3**, d’identifier un mécanisme anti-tampering, de le neutraliser dans Ghidra, puis de vérifier le fonctionnement de l’application.

Les actions documentées par les captures sont :

1. analyse de `libfoo.so` dans Ghidra ;
2. identification d’une routine liée à la détection de modification ;
3. modification de la fonction d’initialisation native ;
4. export de la bibliothèque modifiée ;
5. lancement de l’application Android ;
6. validation du secret attendu.

Ce rapport se concentre sur la partie native visible dans Ghidra. Les étapes de décompilation avec JADX, de modification Smali, de signature de l’APK et de débogage avec GDB ne sont pas illustrées dans les captures disponibles.

---

## 2. Analyse initiale de la bibliothèque native

J’ai ouvert la bibliothèque suivante dans Ghidra :

```text
libfoo.so
```

Dans l’arborescence du programme, j’ai sélectionné la section :

```text
.init_array
```

<img width="586" height="269" alt="image" src="https://github.com/user-attachments/assets/53567120-c042-4f3f-b8da-296ae8774aa8" />

La vue centrale présente le désassemblage de la bibliothèque native, tandis que la partie droite présente le code décompilé de la fonction :

```text
_INIT_0
```

Plusieurs éléments importants sont visibles dans le désassemblage :

```text
Tampering detected! Terminating.
```

ainsi qu’un appel vers une fonction nommée :

```text
goodbye
```

La fonction `_INIT_0` contient également la création d’un thread avec une fonction ressemblant à :

```c
pthread_create(...)
```

Ces éléments indiquent que la bibliothèque démarre une routine de surveillance ou de détection dès son initialisation.

### Interprétation

La section `.init_array` contient des fonctions exécutées automatiquement lors du chargement de la bibliothèque native.

La présence d’une chaîne signalant une détection de modification et d’un appel à `goodbye` suggère que cette routine peut provoquer l’arrêt de l’application lorsqu’une modification ou une instrumentation est détectée.

---

## 3. Neutralisation de la fonction `_INIT_0`

Après avoir identifié la fonction d’initialisation, j’ai modifié son comportement dans Ghidra.

<img width="573" height="347" alt="image" src="https://github.com/user-attachments/assets/97ec6378-c5af-4cba-9f6d-886bfa2c9340" />

Dans la vue décompilée, la fonction apparaît désormais sous la forme suivante :

```c
void _INIT_0(void)
{
    return;
}
```

Dans la vue assembleur, le corps de la fonction a été remplacé par une instruction de retour :

```text
RET
```

### Effet recherché

Cette modification empêche la routine d’initialisation d’exécuter son comportement précédent.

La fonction retourne immédiatement, sans :

* créer le thread de surveillance ;
* effectuer les vérifications initiales ;
* afficher le message de détection ;
* appeler la fonction `goodbye`.

Cette modification vise donc à neutraliser le mécanisme anti-tampering visible dans cette fonction.

---

## 4. Export de la bibliothèque modifiée

Après la modification, j’ai utilisé la fonction d’export de Ghidra.

<img width="445" height="286" alt="image" src="https://github.com/user-attachments/assets/b2e66409-8445-4f0b-9b55-2cdc1655dc99" />

La fenêtre d’export indique :

```text
Format: Original File
```

Le fichier de sortie est nommé :

```text
libfoo.so
```

L’option `Original File` permet d’exporter le fichier binaire en conservant son format natif.

La bibliothèque exportée peut ensuite être replacée dans la structure de l’APK de laboratoire avant sa reconstruction et sa signature.

### Point de vigilance

Le fichier exporté doit être replacé dans le répertoire correspondant à l’architecture utilisée par l’émulateur, par exemple :

```text
lib/arm64-v8a/libfoo.so
```

ou :

```text
lib/x86_64/libfoo.so
```

selon l’architecture de l’environnement Android.

---

## 5. Lancement de l’application

Après préparation de l’environnement Android, l’application **UnCrackable Level 3** a été lancée dans l’émulateur.

<img width="175" height="265" alt="image" src="https://github.com/user-attachments/assets/04606f69-7841-4ab1-929b-1ce17d51d5d8" />

L’écran affiche :

```text
Uncrackable Level 3
```

avec un champ demandant :

```text
Enter the Secret String
```

et un bouton :

```text
VERIFY
```

L’application reste ouverte et permet de saisir une valeur dans le champ.

Aucun message immédiat de fermeture ou de détection de modification n’est visible dans cette capture.

### Observation

Le lancement normal de l’écran principal est cohérent avec la neutralisation du contrôle exécuté pendant l’initialisation de la bibliothèque.

Cependant, cette capture seule ne permet pas de prouver quel fichier natif précis est chargé. Elle constitue une preuve de validation fonctionnelle de l’application dans l’environnement de test.

---

## 6. Validation du secret

Le texte suivant a été saisi dans l’application :

```text
making owasp great again
```

Après avoir appuyé sur le bouton `VERIFY`, l’application a affiché :

```text
Success!
This is the correct secret.
```

<img width="179" height="236" alt="image" src="https://github.com/user-attachments/assets/02e3f662-912d-4b2f-8630-7c511b5f3548" />

Cette boîte de dialogue confirme que la chaîne saisie correspond au secret attendu par l’application.

### Secret validé

```text
making owasp great again
```

---

## 7. Résultats obtenus

| Vérification                                        | Résultat                   |
| --------------------------------------------------- | -------------------------- |
| Bibliothèque `libfoo.so` ouverte dans Ghidra        | Réussi                     |
| Section `.init_array` analysée                      | Réussi                     |
| Fonction `_INIT_0` identifiée                       | Réussi                     |
| Message anti-tampering identifié                    | Réussi                     |
| Appel à `goodbye` identifié                         | Réussi                     |
| Fonction `_INIT_0` remplacée par un retour immédiat | Réussi                     |
| Bibliothèque native exportée                        | Réussi                     |
| Application lancée dans l’émulateur                 | Réussi                     |
| Champ de saisie accessible                          | Réussi                     |
| Secret saisi                                        | `making owasp great again` |
| Message de réussite obtenu                          | Réussi                     |

---

## 8. Analyse technique

La bibliothèque native contenait une fonction exécutée automatiquement au chargement.

Cette fonction semblait mettre en place un mécanisme de protection incluant :

* une routine lancée dans un thread ;
* une détection de modification ;
* un message `Tampering detected! Terminating.` ;
* un appel à une fonction de terminaison.

La fonction a été remplacée par un retour immédiat :

```c
void _INIT_0(void)
{
    return;
}
```

Ce changement supprime le comportement exécuté au démarrage de la bibliothèque.

La bibliothèque a ensuite été exportée au format original afin de permettre sa réintégration dans l’environnement de test.

Enfin, l’application a été lancée et la chaîne attendue a été validée avec succès.

---

## Conclusion

Ce laboratoire m’a permis d’utiliser Ghidra pour analyser une bibliothèque native Android.

J’ai identifié dans `libfoo.so` une routine d’initialisation associée à un mécanisme de détection de modification. La fonction `_INIT_0` a été modifiée afin de retourner immédiatement, puis la bibliothèque a été exportée dans son format d’origine.

L’application **UnCrackable Level 3** a ensuite été lancée dans un émulateur Android.

La chaîne suivante a été validée :

```text
making owasp great again
```

L’application a confirmé le résultat avec le message :

```text
Success! This is the correct secret.
```

**Laboratoire réalisé par Ibtissam EL BEKKALI.**
