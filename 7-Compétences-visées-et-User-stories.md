# Tableau des compétences visées au cours de ce projet :

| Compétences visées | Connaissances | Savoirs | US concernées |
| :----------------: | :-----------: | :-----: | :-----------: |
| Manipuler une d'API REST﻿ | Requêtes http, api rest | Expériences api rest, utilisation régulière de postman﻿| US1, US3, US4 |
| Gestion du temps réel﻿ | Java, Threads, block synchronized en Java﻿ | Expériences avec les threads dans une tâche menée en entreprise﻿ | US2, US4 |
| Liaison et utilisation de client API en Java﻿ | Java, webservices | Utilisation d'api dans le cadre professionnel, et divers tp﻿ | US1, US3 |
| Création d'un client d'api en Java﻿﻿ | Java, webservices﻿ | Connaissance de Java﻿ | US1, US4 |
| Maîtriser la création de widget Android complexes (webview -> imageView / Rafraîchissement fréquents) en java﻿ | Java, Android﻿ | - | US2, US3, US4 |
| Gérer la sécurité liée aux données sensibles﻿ | Connaissance du niveau de sensibilité des données, connaissance des méthodes de sécurisation de données sensibles﻿ | Conscience éveillée au niveau de la protection des données et du niveau de sensibilité des informations financières utilisées﻿ | US1, US2 |
| Création d'un widget Android en Java﻿ | Java, Android | Connaissance en Java et en Android﻿ | US2 |

---

## User Stories et compétences associées :

### US1 : En tant qu'utilisateur, je veux pouvoir connaître la valeur de mon portefeuille Binance spot en donnant les clés de mon api en toute sécurité. ✔️

* **Objectif** : Affichage de la somme contenue dans un portefeuille Binance spot dans une devise commune (EUR/USD).

Tâches associées :

1 - Compiler et utiliser le client api Binance -> **Liaison et utilisation de client API en Java**

2 - Créer un client java de l'api REST nomics pour la conversion dans des devises courantes -> **Manipuler une d'API REST && Création d'un client d'api en Java**

3 - Sécuriser les clés d'api nomics au sein de l'application -> **Gérer la sécurité liée aux données sensibles**

Temps estimé : 4 jours

Semaine de travail : 29/03 -> 02/04

Rapport :

* Pour implémenter cette user story, j'ai d'abord effectué des recherches sur l'api de Binance pour savoir comment je pourrais récupérer mes soldes.  
**Manipuler une d'API REST**

* J'ai rapidement repéré un client java officiel que je ne suis pas parvenu à link à mon projet.
Je ne savais pas d'où venait le problème et j'ai donc d'abord pensé que cela venait de moi, j'ai donc effectuer de nombreux test et poser la question sur stackoverflow :  
https://stackoverflow.com/questions/66852873/how-to-import-binance-java-api-into-an-android-studio-project/66987780#66987780  
**Liaison et utilisation de client API en Java**

* N'ayant pas obtenu de réponse, j'ai décidé de prendre les choses en main et de me documenter sur Maven afin de comprendre la source du problème, j'ai alors compris que l'auteur de la librairie n'avait pas crée le repository Maven, et qu'il fallait au choix le créer soit même en forkant le projet, ou prendre le repository d'un inconnu (pas très sécurisé), ou tout simplement compiler la librairie et lier le fichier au projet.  
**Liaison et utilisation de client API en Java**

* J'ai décidé de compiler la librairie avec Maven et de lier dans Gradle les dépendances, étant donné qu'elles étaient listées dans le fichiers pom.xml du projet maven qu'était cette librairie.  
**Liaison et utilisation de client API en Java**

* À ma grande surprise les importations semblaient entièrement fonctionnelles et j'ai immédiatement pu me connecter avec mes clés d'api que j'avais préalablement généré dans Binance.  
**Liaison et utilisation de client API en Java**

* Je n'ai pas mis longtemps avant de pouvoir afficher dans la console mes soldes dans chaque monnaie, il n'y a pas de requête pour récupérer le solde total d'un portefeuille mais une requête qui affiche pour toutes les monnaies disponible sur la plateforme le solde bloqué et le solde disponible, qu'il soit vide ou non.  
Le client Java n'étant que très peu documenté, je m'inspirais de l'api rest en faisant des tests sur Postman avant de comprendre à quoi correspondaient chaque requêtes.  
**Liaison et utilisation de client API en Java** && **Manipuler une d'API REST**

* Mon second problème a été de connaître le prix de mes investissements dans des devises communes telles que l'euro ou le dollar américain, pour cela j'ai d'abord essayé avec l'api Binance mais celu fût un échec.  
**Liaison et utilisation de client API en Java**

* J'ai utilisé Postman pour effectuer une requête qui m'a donnée toutes les possibilités de conversion de monnaies, je me suis aperçu que toutes mes monnaies étaient convertible en usdt mais pas en btc/eur/usd, j'ai donc utiliser l'usdt pour convertir mes monnaies et j'ai converti l'usdt dans des devises communes.  
**Liaison et utilisation de client API en Java** && **Manipuler une d'API REST**

* Malheureusement il existe de nombreuses cryptomonnaies achetable uniquement dans d'autres monnaies telles que le bitcoin ou d'autres monnaies, en bref mon application crasherait dès que mon portefeuille allait se complexifier un peu. Le second problème était qu'en utilisant l'api Binance pour faire les conversions de prix, je ne pourrais jamais m'étendre à d'autres services de trading tel que Coinbase/Coinbase pro/Kraken/Swissborg etc.  
**Liaison et utilisation de client API en Java**

* Pour cette raison j'ai pris la décision d'utiliser une secondes api, je me suis mis à la recherche de la meilleure api qui pourrait correspondre à mes besoins, cette recherche a pris du temps car au départ je ne trouvais que des api pour les devises communes et non pas les cryptomonnaies. Lorsque j'ai trouvé des api pour les crypto j'ai dû faire face à des api très couteuses où qui ne correspondaient pas à mes besoins. Mon choix s'est finalement porté sur l'api [Nomics](https://nomics.com).  
**Manipuler une d'API REST**

* Une fois ma clé d'api Nomics crée, l'un de mes premiers problèmes a été de savoir comment j'allais la cacher à l'intérieur de l'application et du projet lui-même, chose que je suis finalement parvenu à faire en créant une variable d'environnement au sein du projet.  
**Gérer la sécurité liée aux données sensibles** && **Création d'un client d'api en Java﻿﻿**

* Enfin, je me suis documenté sur l'envoie/réception de requêtes http sur Android en Java. J'ai pu effectuer mes premières requêtes sans trop de problèmes mais le côté asynchrone de celles-ci devenait un problème par rapport au client d'api Binance lui même dont les requêtes étaient toutes synchrones.  
**Manipuler une d'API REST** && **Liaison et utilisation de client API en Java** && **Création d'un client d'api en Java﻿﻿**

* Le but était que le service Binance que j'avais crée effectue une requête avec le client d'api Binance et renvoie le résultat traité à l'api Nomics. J'ai buté pendant plusieurs jours car je n'arrivais pas à faire fonctionner les deux requêtes ensemble comme désiré.
Finalement, en additionnant plusieurs solutions je suis parvenu à mes objectifs avec la propreté de code escomptée.  
**Manipuler une d'API REST** && **Liaison et utilisation de client API en Java** && **Création d'un client d'api en Java**

---

### US2 : En tant qu'utilisateur, je veux pouvoir connaître la valeur la plus récente possible de mon portefeuille Binance spot depuis la page d'accueil de mon smartphone. ✔️

* **Objectif** : Affichage du solde d'un portefeuille depuis un widget et actualisation de celui-ci.

Tâches associées :

1 - Création d'un widget simple -> **Création d'un widget Android simple en Java**

2 - Actualiser automatiquement la valeur -> **Gestion du temps réel**

3 - Enregistrer les clés d'api de l'utilisateur de manière sécurisée -> **Gérer la sécurité liée aux données sensibles**

Temps estimé : 2 jours

Semaine : 06/04 --> 09/04

Rapport :

* J'ai commencé petit à petit en créant un widget via Android Studio puis en me documentant sur la création de widget basique.  
**Création d'un widget Android simple en Java**

* J'ai fais évoluer petit à petit le Widget tout au long du projet. Mais j'avais des problèmes avec l'actualisation automatique de celui-ci.  
**Création d'un widget Android simple en Java** && **Gestion du temps réel**

* J'ai compris que l'actualisation des widget ne pouvait nativement pas se faire toutes les moins de 30 minutes. L'utilisation des "Alarm" était nécessaire, cela permet de forcer l'actualisation plus fréquente des widget mais draine très fortement la batterie.  
**Gestion du temps réel** && **Maîtriser la création de widget Android complexes**

* En utilisant les Alarm je suis parvenu à actualiser la valeur mais je n'étais pas satisfait du résultat en raison du vidage de la batterie. J'ai décidé d'actualiser le widget toutes les 30 minutes avec un bouton d'actualisation.  
**Création d'un widget Android simple en Java** && **Maîtriser la création de widget Android complexes**

* Finalement j'ai ajouté une listView avec toutes les monnaies et leur détail au sein de l'interface de l'application et du widget lui-même qui s'est avéré bien fonctionner.
Je n'ai trouvé aucune application dans le playstore qui permettent de faire quelque chose de semblable alors qu'il s'agit pourtant de quelque chose de quasi nécessaire...  
**Création d'un widget Android simple en Java** && **Maîtriser la création de widget Android complexes**

---

### US3 : En tant qu'utilisateur, je veux pouvoir connaître l'évolution d'une valeur monétaire sur un Widget. ✖️

* **Objectif** : Affichage de l'évolution d'une valeur (portefeuille).

Tâches associées :

1 - Utilisation du client Binance pour récupérer les soldes de chaque monnaies -> **Liaison et utilisation de client API en Java**

2 - Utilisation du client Nomics fraichement crée pour récupérer la valeur de chaque monnaies possédées -> **Manipuler une d'API REST**

3 - Traitement des données de Nomics et de Binance pour afficher un pourcentage d'évolution sur 3 périodes : 24h / 7J / 1M -> **Manipuler une d'API REST** / **Liaison et utilisation de client API en Java**

4 - Mise à jour du widget -> **Création d'un widget Android complexe en Java**

Temps estimé : 2 jours

Semaine : 06/04 --> 09/04

Rapport :

* J'ai prévu les tâches dans le backlog car je sais exactement comment procéder mais le temps m'a malheureusement manqué.

---

### US4 : En tant qu'utilisateur, je veux pouvoir connaître l'évolution de la valeur d'une valeur de manière intuitive sur la page d'accueil de mon smartphone. ✖️

* **Objectif** : Affichage du graphique d'évolution d'une valeur monétaire sur un widget.

Tâches associées :

1 - Créer un widget paramétrable sur la monnaie voulu et la monnaie de conversion voulue. -> **Maîtriser la création de widget Android complexes**

2 - Créer la requête souhaitée dans le client Nomics pour récupérer le chart voulu. -> **Création d'un client d'api en Java** et **Manipuler une d'API REST** 

3 - Créer une webview et savoir la convertir pour la placer dans un widget. -> **Maîtriser la création de widget Android complexes**

4 - Update le(s) widget toutes les minutes -> **Gestion du temps réel** et **Maîtriser la création de widget Android complexes**

Temps estimé : 3 jours

Semaine : -

Rapport :

* J'ai remarqué que les application semblables disponibles sur le playstore n'affichaient JAMAIS la vraie évolution du portefeuille mais seulement l'évolution des monnaies actuellement présenets dans celui-ci.
Je compte donc récupérer l'historique des mouvements de fonds afin d'être capable de calculer en tout temps la valeur réel d'un portefeuille.
Malheureusement le temps m'a manqué également.

Pour un suivi à jour du projet dans le temps, veuillez vous référer au [Miro](https://miro.com/app/board/o9J_lNE7J0U=/).