# 11. Cinq autour de la table {.unnumbered}
*Quelle est la bonne taille d'une équipe ?*

Le travail est dessiné, les étapes sont réparties. Combien faut-il être pour le faire tourner ?

On voit circuler deux images de l'avenir. Dans la première, une personne seule, entourée d'agents, dirige l'équivalent d'une entreprise. Dans la seconde, rien ne change : on garde l'équipe de neuf personnes, et l'on donne un assistant à chacune.

La première image fait rêver, la seconde rassure. Toutes deux me semblent fausses. L'IA réduit bien la taille utile d'une équipe. Mais elle ne la réduit pas jusqu'à un, et la raison n'a rien à voir avec la productivité.

En juillet 2025, la Commonwealth Bank, en Australie, annonce la suppression de 45 postes de son service client, repris par un robot vocal. Selon le syndicat, les appels augmentent, on propose des heures supplémentaires et des chefs d'équipe décrochent eux-mêmes. En août, la banque revient sur sa décision. Elle parle d'une erreur, admet n'avoir pas pris en compte tous les éléments utiles et présente ses excuses aux salariés.¹

Quarante-cinq postes, c'est peu pour une banque. L'aveu est rare, et précieux : l'outil existait, le calcul de l'effectif était faux.

## Pourquoi les équipes grossissent, et ce qu'elles y perdent {.unnumbered}
Frederick Brooks dirigeait chez IBM un grand projet logiciel en retard. Il recourut au remède habituel : il renforça l'équipe. Le retard s'aggrava. Il en tira en 1975 une loi restée célèbre : ajouter des personnes à un projet en retard le retarde encore.²

L'explication relève de l'arithmétique. Dans un groupe de cinq, il existe dix paires de personnes qui doivent s'entendre. À sept, vingt et une. À dix, quarante-cinq. Les bras s'ajoutent, les relations se multiplient. Un consultant, V. A. Graicunas, avait fait un calcul voisin dès 1933, en comptant aussi les sous-groupes : un chef passe de 100 relations possibles avec cinq subordonnés à 222 avec six.³

Nous sous-estimons ce coût, et d'autant plus que l'équipe est grande. Des chercheurs l'ont montré avec un simple jeu de construction. À deux, l'assemblage demandait 36 minutes de travail cumulé ; à quatre, 53. Les participants avaient prévu 23 et 30.⁴

Quant à la taille préférée, une étude ancienne de Richard Hackman et Neil Vidmar la situe autour de 4,6 personnes.⁵ On cite ce chiffre comme une loi de la nature. Il mesurait un sentiment, celui de n'être ni trop ni trop peu. Gardons-le comme un repère.

Si la coordination coûte si cher, pourquoi constituer de grandes équipes ? Parce qu'il fallait réunir assez de bras et de compétences. L'IA affaiblit précisément cette raison.

## Pourquoi le plafond descend {.unnumbered}
L'expérience la plus instructive a été menée chez Procter & Gamble, avec 791 professionnels chargés d'imaginer de nouveaux produits. Certains travaillaient seuls, d'autres à deux, avec ou sans IA. Une personne seule avec l'IA atteignait la qualité d'un binôme sans elle. L'outil gommait en partie la frontière entre les métiers : les techniciens proposaient des idées plus commerciales, et les commerciaux des idées plus techniques.⁶

Si chacun couvre plus de terrain, on a moins besoin d'un sixième et d'un septième spécialiste. Le bénéfice d'une personne de plus baisse. Le coût des relations, lui, ne baisse pas. Le point d'équilibre se déplace vers le bas.

L'étude a deux limites. Il s'agissait d'un exercice d'une journée, non d'un service à faire tourner pendant trois ans. Et le binôme avec IA ne faisait guère mieux que la personne seule avec IA, d'où une conclusion hâtive : « les équipes ne servent plus ».

Une autre expérience invite à la prudence. Avec 2 234 participants qui rédigeaient des publicités, les duos formés d'un humain et d'une IA produisaient 50 % de plus par personne. Mais leurs textes étaient aussi plus semblables.⁷ Le débit augmente, la diversité s'amenuise. Or de la diversité naît l'idée que l'on n'attendait pas, et souvent aussi l'alerte.

Trois auteurs de Google DeepMind ont donné en octobre 2026 une forme théorique à cette intuition. Ils séparent deux qualités que l'on confond : la compétence, qui fait bien une tâche, et la coordination, qui permet de grandir sans se gêner. Dans leur modèle, des humains aux talents complémentaires peuvent battre une IA plus forte que l'humain moyen, parce que les copies d'un même modèle partagent les mêmes faiblesses. Une IA plus compétente peut réduire la taille des entreprises. Une IA qui se coordonnerait mieux que nous ferait l'inverse, et brusquement.⁸ Ce sont des équations, non des observations. J'en retiens une question à poser chaque année : nos agents travaillent-ils mieux, ou travaillent-ils mieux *ensemble* ? Seule la seconde réponse devrait vous faire redessiner l'organigramme.

## Pourquoi le plancher ne descend pas {.unnumbered}
Imaginez maintenant la personne seule, brillante, entourée de ses agents. Elle a construit un système qui traite les demandes des clients. Il fonctionne.

Qui vérifie ? Elle. Qui décide de ce qui est acceptable ? Elle. Qui répond quand elle est en vacances ? Personne. Et le jour où elle part, qui sait comment cela marche ?

Ces questions ignorent la vitesse et visent ce qu'une organisation doit garantir. Quatre obligations en découlent, qui forment un plancher.

- **Celui qui construit ne juge pas son propre travail.** C'est une vieille règle de la comptabilité et de l'aviation.
- **Toute chose critique est connue de deux personnes.** Sinon, une grippe devient un incident.
- **Quelqu'un répond du résultat devant les clients.** Il connaît le métier, pas seulement l'outil.
- **Quelqu'un est là quand cela s'arrête.**

Faites le compte. Un responsable du métier, deux personnes qui construisent, une qui évalue : quatre. Une pour faire tourner : cinq.

## L'équipe de cinq {.unnumbered}
Je recommande donc une cellule de cinq, avec une tolérance de quatre à six.

| Rôle | Nombre | Ce que les agents prennent | Ce qu'ils ne prennent pas |
|---|:---:|---|---|
| Responsable du métier | 1 | Les synthèses, le suivi | Fixer ce qui est acceptable, en répondre |
| Constructeurs | 2 | Une bonne part du code, des tests, de la documentation | Choisir l'architecture, comprendre où cela touche le reste |
| Évaluateur | 1 | L'exécution des contrôles | Dire ce qu'est une bonne réponse |
| Exploitant | 1 | La surveillance, le premier diagnostic | Décider d'arrêter |

Ce sont des rôles avant d'être des postes. Un évaluateur ou un exploitant peut servir plusieurs cellules ; il ne peut pas évaluer ce qu'il a construit.

| | Petite entreprise | Grande entreprise |
|---|---|---|
| **Métier** | Le dirigeant ou un responsable | Un responsable par cellule |
| **Construction** | Une personne et un prestataire | Deux personnes |
| **Évaluation** | Quelqu'un du métier, qui n'a rien construit | Une personne, parfois partagée entre cellules |
| **Exploitation** | Partagée ou confiée à un tiers | Une personne, parfois partagée entre cellules |

Au-dessous de quatre, il manque un rôle ou une doublure. On peut l'accepter quelques mois pour explorer, sans client au bout. Au-dessus de six, il faut une bonne raison : un domaine très réglementé, plusieurs pays. À partir de neuf, on scinde.

Je dois au lecteur une précision. Je n'ai trouvé aucune étude qui compare, sur plusieurs années et en conditions réelles, des équipes de trois personnes équipées d'agents à des équipes plus nombreuses. Quiconque vous présente une taille idéale démontrée s'avance trop, moi compris. Ce que vous venez de lire est un raisonnement. Ses hypothèses sont sur la table, vous pouvez les contester une par une.

## L'autre équipe, celle qui traite le flux {.unnumbered}
La cellule de cinq construit et entretient. Une autre équipe travaille chaque jour avec les agents : les conseillers, les superviseurs, les gestionnaires de dossiers. Combien en faut-il ?

Des ratios circulent : un humain pour dix agents, pour cinquante, pour cent. Ils sont dépourvus de sens. Des spécialistes de robotique ont établi en 2004 de quoi dépend le nombre de machines qu'un opérateur peut suivre : du temps pendant lequel chacune se débrouille seule, rapporté au temps d'attention qu'elle réclame.⁹ Dix agents qui appellent sans cesse épuisent leur superviseur. Cent agents silencieux ne lui coûtent rien, jusqu'au jour où ils appellent tous ensemble.

L'effectif doit donc couvrir le plus exigeant de trois besoins.

**Superviser** : traiter les cas que la machine renvoie, et en contrôler quelques autres.

**Reprendre** : assurer à la main la partie vitale du service si tout s'arrête. Après ce que nous avons vu dans l'introduction, ce n'est plus une hypothèse d'école.

**Transmettre** : former assez de débutants pour avoir encore des experts dans cinq ans.

Prenons un service qui traite dix mille dossiers par mois. Avant, il occupait une quinzaine de personnes. Si la machine renvoie un dossier sur cinq, quatre personnes suffisent à la supervision. Mais pour assurer à la main 40 % du flux en cas de panne, il en faut six.¹⁰ Le bon effectif n'est pas quatre. Il est de six au moins, peut-être plus si l'on compte la relève.

Descendre à quatre procure une économie visible et crée un risque invisible. C'est vendre son assurance et inscrire le prix de vente dans ses bénéfices.

Verdal n'a même pas fait ce calcul. Aux réclamations, on ne remplace pas onze départs sur quarante postes. Personne n'a choisi vingt-neuf. C'est ce qui reste quand on laisse la pyramide des âges décider.

## Que faire de la différence ? {.unnumbered}
Entre quinze et six, il y a neuf personnes. Un chapitre sur la taille des équipes ne saurait les passer sous silence.

Trois voies existent. La première consiste à faire plus : absorber la croissance, traiter les demandes refusées jusque-là, rappeler les clients oubliés. La deuxième consiste à changer d'emploi : orienter les personnes vers les travaux où les bras manquent. La troisième consiste à supprimer les postes.

La troisième existe, je ne le nierai pas. Elle est cependant minoritaire. Dans une enquête de Gartner de l'été 2026 auprès de 275 responsables de service client, 21 % disaient avoir réduit leurs effectifs de conseillers à cause de l'IA ; 71 % déplaçaient des conseillers vers d'autres rôles.¹¹ Et je constate que ceux qui vont vite reviennent parfois sur leurs pas. En 2026, l'entreprise américaine Block a annoncé ramener ses effectifs de plus de 10 000 à moins de 6 000 personnes.¹² Quelques semaines plus tard, la presse rapportait le rappel d'une poignée de salariés.¹³ Deux cas publics, cette entreprise et la banque australienne, ne prouvent rien. Ils illustrent une vérité tardive : on découvre ce que savait une personne quand elle n'est plus là.

Chaque voie a ses raisons. Une seule est indéfendable : ne pas choisir, laisser neuf personnes dans l'incertitude et compter leur temps comme un gain. Si la destination du temps libéré ne peut s'écrire, il n'en aura aucune, et vos équipes l'auront compris avant vous.

## Le rêve de l'entreprise d'une personne {.unnumbered}
Revenons à la première image. Elle n'est pas absurde. Des personnes seules lanceront, avec des agents, des activités qui demandaient hier dix salariés. Certaines réussiront très bien.

Mais regardez ce qu'elles vendent quand elles grandissent. Le premier gros client demande qui prend le relais en cas d'absence, qui a contrôlé les données, qui est assuré. Ce client n'achète pas une production, il achète quelqu'un qui en répond demain. **On peut produire seul. On ne peut pas être fiable seul très longtemps.**

## Et si je me trompais ? {.unnumbered}
**Les agents pourraient tenir les rôles que je réserve aux humains.** Pourquoi pas un agent évaluateur, indépendant de l'agent constructeur ? C'est utile, et le chapitre précédent l'a recommandé. Mais les modèles partagent une partie de leurs erreurs, comme nous l'avons vu au chapitre 8. Un contrôle qui se trompe en même temps que ce qu'il contrôle ne contrôle rien. Si cela changeait, mon chiffre baisserait.

**Cinq, c'est trop pour une petite entreprise.** Oui, si chacune devait tout avoir. Une même personne peut tenir deux rôles, et l'exploitation ou l'évaluation peuvent se partager entre entreprises. L'important est de savoir quel rôle on n'a pas.

**Je sous-estime peut-être le plaisir d'être nombreux.** Les grandes équipes sont lentes, et elles sont aussi des lieux où l'on apprend, où l'on rit, où l'on est remplacé sans drame. Des équipes de cinq très efficaces et très seules seraient une mauvaise affaire. Il faudra leur donner des voisins.

**D'autres mesures me contredisent, et d'autres me rassurent.** En 2016, des chercheurs ont confié une tâche complexe, cartographier une crise à partir de messages, à 47 équipes d'une à trente-deux personnes. Chacun relâchait un peu son effort dans les groupes nombreux. Les plus grands faisaient pourtant mieux qu'un nombre égal de personnes isolées.¹⁴ Quand un travail se divise bien et que l'urgence commande, cinq ne suffiront pas. À l'inverse, les jeunes pousses américaines nées avec l'IA emploient environ un quart de personnes en moins que leurs semblables, pour une valorisation comparable.¹⁵ Ni l'une ni l'autre de ces études ne porte sur un service installé dans une grande maison. Mon chiffre vaut pour la cellule qui construit, et il attend encore sa preuve.

## À essayer lundi {.unnumbered}
Prenez l'équipe qui fait tourner votre système le plus important. Rayez un nom au hasard sur la liste. Que s'arrête-t-il ? Rayez-en un autre. Continuez jusqu'à ce qu'il soit impossible de travailler.

Le nombre qui reste au tableau est votre plancher. Il est rarement celui du budget.

---

### Notes {.unnumbered}
1. *Information Age*, Australian Computer Society, 21 août 2025. Les éléments sur le volume d'appels viennent du syndicat FSU ; l'article ne donne pas la version de la banque sur ce point.
2. Frederick P. Brooks, *The Mythical Man-Month*, Addison-Wesley, 1975.
3. V. A. Graicunas, « Relationship in Organization », 1933, cité par Ethan Mollick, « The Organizational AI Gap », *One Useful Thing*, 30 novembre 2026.
4. Bradley R. Staats, Katherine L. Milkman et Craig R. Fox, « The team scaling fallacy: Underestimating the declining efficiency of larger teams », *Organizational Behavior and Human Decision Processes*, vol. 118, n° 2, 2012, p. 132-142.
5. J. Richard Hackman et Neil Vidmar, « Effects of Size and Task Type on Group Performance and Member Reactions », *Sociometry*, vol. 33, n° 1, 1970, p. 37, d'après « The power of number 4.6 », *Fortune*, 12 juin 2006. Groupes de 2 à 7 étudiants, sur des tâches de quinze minutes. Les participants disaient dans quelle mesure leur groupe leur semblait trop petit, puis trop grand ; 4,6 est le point où les deux courbes se croisent (Sheila Margolis, « What Is the Optimal Group Size for Decision-making? », janvier 2011). Le résumé de l'étude ne donne pas le chiffre de 4,6 ; il indique que la taille pesait peu sur la performance et que les paires étaient les plus satisfaites. Résumé consulté, texte intégral à récupérer.
6. Fabrizio Dell'Acqua et al., « The Cybernetic Teammate: A Field Experiment on Generative AI and Teamwork », *Organization Science*, vol. 37, n° 4, 2026. Plusieurs auteurs appartiennent à l'entreprise étudiée.
7. Harang Ju et Sinan Aral, *Collaborating with AI Agents*, arXiv 2503.18238, version d'octobre 2026.
8. Alex Imas, Andrew Koh et Shane Legg, *Organizing Intelligence*, Google DeepMind, 29 octobre 2026. Modèle économique théorique ; les auteurs précisent qu'il n'engage pas leur employeur, qui vend des modèles d'IA.
9. Dan R. Olsen et Stephen B. Wood, « Fan-out: Measuring Human Control of Multiple Robots », *CHI 2004*. La transposition aux agents logiciels est de l'auteur.
10. Exemple construit : 10 minutes par dossier avant, 110 heures utiles par personne et par mois, 5 % des dossiers non renvoyés contrôlés en 8 minutes, dossiers renvoyés traités en 12 minutes.
11. Gartner, enquête auprès de 275 responsables de service client, juillet-août 2026, publiée le 5 novembre 2026. La même enquête relève 45 % de gels d'embauche.
12. Annonce du 26 février 2026, rapportée par The Block et par *Fortune*, 17 avril 2026.
13. Technext, 19 mars 2026, d'après les messages d'environ quatre salariés ; selon l'un d'eux, l'entreprise a invoqué une erreur administrative. Voir aussi la prévision de Gartner, février 2026, selon laquelle la moitié des entreprises ayant réduit leur service client au nom de l'IA réembaucheraient d'ici 2027 : c'est une prévision, non un constat.
14. Andrew Mao, Winter Mason, Siddharth Suri et Duncan J. Watts, « An Experimental Study of Team Size and Performance on a Complex Task », *PLoS ONE*, vol. 11, n° 4, 2016, e0153048. Expérience en ligne, antérieure à l'IA générative. La comparaison oppose des équipes à des personnes seules, non à plusieurs petites équipes.
15. Hyunjin Kim et Rembrand Koning, *AI-Native Firms*, INSEAD, document de travail 2026/46/STR, juillet 2026. Entreprises passées par Y Combinator ou financées par le capital-risque entre 2020 et 2024. Résumé consulté.
