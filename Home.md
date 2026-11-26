Introduction et Bases de Python Sous Windows

• Téléchargement : Rendez-vous sur le site officiel et cliquez sur le bouton Download for Windows pour [récupérer l'installateur](https://code.visualstudio.com/download)
• Lancement : Double-cliquez sur le fichier téléchargé et acceptez les termes du contrat de licence.
• Options recommandées : Cochez les cases Ajouter l'action "Ouvrir avec Code" au menu contextuel et Ajouter au PATH pour lancer l'éditeur depuis le terminal.
• Finalisation : Cliquez sur Installer, patientez quelques secondes, puis cliquez sur Terminer pour ouvrir le logiciel.

Installation de Python sur Visual Studio Code : 
Après avoir installé Visual Studio Code, j'ai procédé à l'installation de Python directement depuis l'éditeur, en utilisant l'extension officielle Python développée par Microsoft.
Les étapes sont les suivantes :
• Ouverture de VS Code : J'ai lancé Visual Studio Code sur mon ordinateur.
• Accès aux extensions : Dans la barre latérale gauche, j'ai cliqué sur l'icône Extensions (ou utilisé le raccourci Ctrl + Shift + X).
• Recherche de l'extension : Dans la barre de recherche, j'ai tapé « Python ».
• Installation : J'ai sélectionné l'extension officielle Python, publiée par Microsoft, puis j'ai cliqué sur Installer.
• Configuration : Une fois l'extension installée, VS Code m'a permis de sélectionner l'interpréteur Python utilisé pour exécuter mes programmes.

Installation de Python et configuration sur Visual Studio Code :

Après avoir installé Visual Studio Code, j'ai procédé à l'installation du langage Python afin de pouvoir développer et exécuter mes premiers programmes.
1. Téléchargement de Python
 •Je me suis rendu sur [le site officiel de Python](https://www.python.org/)
 •J'ai accédé à la rubrique Downloads.
 •J'ai téléchargé la version Python 3.15.2 pour Windows.
 •Une fois le téléchargement terminé, j'ai lancé le fichier d'installation .exe.

3. Installation de Python
 •J'ai ouvert le fichier d'installation téléchargé.
 •J'ai vérifié les options d'installation.
 •J'ai lancé l'installation de Python.
 •J'ai attendu que le processus se termine.

4. Premier programme : boucle, saisie utilisateur et affichage

Pour tester l'exécution de Python dans VS Code, j'ai écrit un premier script qui demande un nom cinq fois de suite avant d'afficher un message de fin.

```python
for i in range(5):
    nom = input("Quel est votre nom ? ")
    print("Bienvenue", nom)

print("Fin du programme")
```
6. Deuxième programme : boucle `while`, calculs et nettoyage de saisie (`HelloMan-inf.py`)

Ce second script, nommé HelloMan-inf.py, répète des opérations mathématiques tant que l'utilisateur répond `"OUI"` (même avec des espaces ou des minuscules).

```python

# Crée et initialise une variable reponse à "OUI"
reponse = "OUI"

# Crée une boucle while qui continue tant que la variable reponse est égale à "OUI"
while reponse == "OUI":
    # Demander la saisie de deux valeurs à l'utilisateur et les convertir en float
    valeur1 = float(input("Quelle est votre première valeur ? "))
    valeur2 = float(input("Quelle est votre deuxième valeur ? "))

    # Affiche le résultat de l'addition et de l'exponentiation des deux valeurs
    print("Le résultat de", valeur1, "+", valeur2, "=", valeur1 + valeur2)
    print("Le résultat de", valeur1, "^", valeur2, "=", valeur1 ** valeur2)

    # Demande à l'utilisateur s'il veut continuer, supprime les espaces et passe en majuscules
    reponse = input("Voulez-vous continuer ? ")
    reponse = reponse.strip().upper()
    print(reponse)

print("Fin du programme")

```

