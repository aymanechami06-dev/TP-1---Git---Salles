# TP 1 – Premiers pas avec Git

**Module : DevOps**  
**Réalisé par : Aymane Chami**

Dépôt GitHub : https://github.com/aymanechami06-dev/TP-1---Git---Salles

---

## Étape 1 – Configuration de Git

**Objectif :** vérifier l'installation de Git et configurer l'identité utilisée pour les commits.

Commandes utilisées :

```bash
git --version
git config --global user.name "Prenom Nom"
git config --global user.email "prenom.nom@exemple.com"
git config --global --get user.name
```

J'ai vérifié que Git était installé, puis j'ai configuré mon nom et mon adresse e-mail. Ces informations permettent d'identifier l'auteur des commits.

![Étape 1 – Configuration de Git](captures/etape-01.png)

---

## Étape 2 – Créer le dépôt et enregistrer la première version

**Objectif :** créer le dépôt local et enregistrer les fichiers du projet.

Commandes utilisées :

```bash
git init -b main
git status
git add README.md message.txt reservations.txt
git status
git commit -m "Creer le projet de reservation"
git log --oneline -3
```

J'ai initialisé le dépôt sur la branche `main`. La commande `git add` prépare les fichiers à enregistrer, `git commit` crée une version dans l'historique et `git log` affiche les commits.

![Étape 2 – Création du dépôt](captures/etape-02.png)

---

## Étape 3 – Ajouter une salle

**Objectif :** modifier le fichier `reservations.txt` et vérifier le changement avant de l'enregistrer.

Ligne ajoutée :

```text
Salle C | 14:00-15:00 | Libre
```

Commandes utilisées :

```bash
git status
git diff
git add reservations.txt
git diff --staged
git commit -m "Ajouter la salle C"
git status
```

`git status` indique les fichiers modifiés. `git diff` affiche les changements qui ne sont pas encore préparés. Après `git add`, `git diff --staged` affiche les changements prêts à être enregistrés. Le commit sauvegarde cette nouvelle version.

![Étape 3 – Ajout de la salle C](captures/etape-03.png)

---

## Étape 4 – Utiliser les branches et résoudre un conflit

**Objectif :** travailler sur deux branches et fusionner leurs modifications.

Commandes utilisées :

```bash
git switch -c feature/message-email
git add message.txt
git commit -m "Ajouter le message e-mail"
git switch main
git add message.txt
git commit -m "Ajouter le message SMS"
git merge feature/message-email
git status
```

J'ai créé la branche `feature/message-email` et modifié le message de confirmation pour l'e-mail. Sur `main`, le message a été modifié pour le SMS. Comme les deux branches ont changé la même ligne de `message.txt`, Git a signalé un conflit pendant la fusion.

![Étape 4 – Conflit de fusion](captures/etape-04%20conflit.png)

Pour résoudre le conflit, j'ai modifié le fichier et conservé le texte suivant :

```text
Votre reservation est confirmee. Une notification
est envoyee par e-mail ou SMS.
```

Puis j'ai exécuté :

```bash
git add message.txt
git commit -m "Resoudre le conflit de message"
git log --graph --oneline --all -6
```

Après la correction, `git add` indique à Git que le conflit est résolu. Le commit termine la fusion. La commande `git log --graph` permet de visualiser l'historique des branches.

![Étape 4 – Résolution du conflit](captures/etape-04%20resolution.png)

---

## Étape 5 – Partager le dépôt sur GitHub

**Objectif :** connecter le dépôt local au dépôt distant et envoyer la branche principale.

Commandes utilisées :

```bash
git remote add origin https://github.com/aymanechami06-dev/TP-Git-Salles.git
git remote -v
git push -u origin main
```

J'ai associé le dépôt local au dépôt GitHub avec le nom `origin`. `git remote -v` permet de vérifier l'adresse du dépôt distant. Enfin, `git push -u origin main` envoie la branche `main` sur GitHub.

![Étape 5 – Partage sur GitHub](captures/etape-05.png)

---

## Étape 6 – Demander une revue de code

**Objectif :** proposer une modification et demander à un binôme de la relire.

J'ai utilisé les commandes suivantes :

```bash
git switch main
git switch -c feature/annulation
```

J'ai ajouté à la fin de `README.md` la phrase demandée :

```text
Une reservation peut etre annulee par un utilisateur.
```

Puis j'ai exécuté :

```bash
git add README.md
git commit -m "Decrire l'annulation"
git push -u origin feature/annulation
```

J'ai créé une branche séparée pour cette modification, puis je l'ai publiée sur GitHub. La suite consiste à ouvrir une Pull Request de `feature/annulation` vers `main` et à demander à un binôme de relire le changement. La revue permet de vérifier la modification avant sa fusion.

![Étape 6 – Publication de la branche annulation](captures/etape-06.png)

**Lien du dépôt GitHub :**  
https://github.com/aymanechami06-dev/TP-Git-Salles

---

## Réponses aux questions

**1. À quoi sert le nom donné à Git ?**  
Il permet d'identifier l'auteur des commits.

**2. Que fait `git init` ? Quelle différence entre `git add` et `git commit` ?**  
`git init` crée un dépôt Git. `git add` prépare les fichiers modifiés. `git commit` enregistre les changements préparés dans l'historique.

**3. À quel moment la nouvelle ligne entre-t-elle dans l'historique ?**  
Elle entre dans l'historique lorsque le commit est effectué.

**4. Pourquoi Git a-t-il signalé un conflit ? Quelle commande confirme la résolution ?**  
Le conflit est apparu parce que les deux branches avaient modifié la même ligne. Après avoir corrigé le fichier, `git add message.txt` indique que le conflit est résolu. Le commit termine ensuite la fusion.

**5. Quelle différence entre `clone`, `commit`, `push` et `pull` ?**  
`clone` copie un dépôt distant sur l'ordinateur. `commit` enregistre une version localement. `push` envoie les commits vers le dépôt distant. `pull` récupère les changements du dépôt distant et les intègre au dépôt local.

**6. Pourquoi relire le travail d'un autre étudiant ?**  
La revue permet de repérer des erreurs et de vérifier que la modification est claire et correcte avant de la fusionner.

---

## Bilan

Dans ce TP, j'ai appris à vérifier l'état du dépôt avec `git status`, à préparer les changements avec `git add`, à enregistrer des versions avec `git commit`, à envoyer et récupérer le travail avec `git push` et `git pull`, et à réunir des branches avec `git merge`.
