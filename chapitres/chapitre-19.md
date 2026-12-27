# 19. Compter juste {.unnumbered}
*Où passe l'argent des gains ?*

Un projet présenté au comité de Verdal : 600 000 euros de gains par an, 1,4 million d'investissement. Quelqu'un divise. Retour en vingt-huit mois. Hochements de tête, on vote.

Personne n'a demandé ce que le système coûtait à faire tourner. Réponse, page 34 : 550 000 euros par an. Le gain réel est donc de 50 000 euros. Refaites la division. Le retour n'est plus de vingt-huit mois. Il est de vingt-huit *ans*.¹

Fréquente, l'erreur penche toujours du côté qui flatte. Un chapitre sur l'argent se doit de commencer par ce constat : **les erreurs honnêtes, en matière d'IA, sont presque toutes optimistes.**

Ces gains introuvables sont plus vieux que l'IA. Le gouvernement britannique avait regroupé la paie, les achats et la comptabilité de ses ministères dans deux centres communs. On attendait 128 millions de livres d'économies par an. L'organisme qui contrôle les comptes de l'État est passé après deux ans et demi : 94 millions dépensés, 90 millions économisés. Deux clients sur les vingt-six prévus avaient rejoint la plateforme commune.²

Aucun mensonge là-dedans. On avait compté les économies d'une organisation que les ministères n'avaient pas encore adoptée.

## Le paradoxe de la minute gagnée {.unnumbered}
Interrogez les salariés : ils gagnent du temps. Interrogez les comptes : ils n'en gardent aucune trace.

Deux chercheurs ont relié, au Danemark, les réponses des salariés sur leur usage des assistants et les registres administratifs des salaires et des heures. Les utilisateurs rapportent des gains. Deux ans après l'arrivée de ces outils, l'effet moyen sur les salaires et les heures travaillées reste indiscernable de zéro, et les auteurs peuvent exclure un effet supérieur à 2 %.³ Du côté des entreprises, le premier chapitre a donné la mesure : un gros tiers seulement voit un effet sur le résultat, et cette part ne progresse pas.

Le sentiment d'aller vite est lui-même un mauvais témoin. En 2025, l'organisme METR a fait travailler des développeurs expérimentés avec et sans IA : ils mettaient 19 % de temps en plus avec elle, tout en croyant en gagner. L'organisme juge aujourd'hui ce résultat dépassé et pense que les outils récents font gagner du temps, sans pouvoir dire combien.⁴ Au printemps 2026, il a interrogé 349 professionnels de la technique. En médiane, ils s'estiment trois fois plus rapides, mais jugent la valeur de leur travail multipliée par 1,4 à 2 seulement.⁵ Ce sont des impressions, recueillies auprès de volontaires. L'écart entre les deux nombres est la vraie leçon : **aller trois fois plus vite ne vaut pas trois fois plus.** Gardez-le en mémoire quand on vous promettra dix.

Où sont passées les minutes ? Elles se sont évaporées. Dix minutes gagnées par jour et par personne font une somme impressionnante dans un tableur. Dans la vie, elles deviennent un café, un courriel de plus, une vérification supplémentaire, un départ à l'heure. Rien de scandaleux à cela ; on peut même y voir un progrès. Mais certainement pas une économie. Chez Verdal, cinquante mille heures sont parties ainsi, et l'on a cru que quelqu'un les cachait.

Une heure libérée n'atteint le résultat que par trois portes. Elle supprime une dépense. Elle évite une embauche. Ou elle permet de faire plus, et quelqu'un l'achète. **Si l'on ne peut pas dire laquelle des trois avant de commencer, il n'y a pas de gain, il y a du temps.** Écrivez la destination au départ. Vous l'avez peut-être déjà promise aux élus, au chapitre 13 : c'est la même phrase.

## La facture que l'on oublie {.unnumbered}
Tous les regards se fixent sur le prix des modèles. Ils se trompent de compteur.

Il s'effondre, en effet, et selon l'estimation du chapitre 5, il pèse moins d'un dixième de la dépense d'un programme. Le reste est du travail humain : remettre les données en ordre, écrire les règles, relier les systèmes, former, négocier.

Et surtout, vérifier. Produire un premier jet ne coûte presque plus rien. S'assurer qu'il est juste coûte autant qu'avant, parfois plus, car il est mieux écrit. Un projet qui budgète le modèle sans budgéter la relecture ressemble à un restaurant qui aurait oublié la vaisselle.

Cela ne dispense pas de surveiller le modèle. Une fois l'usage répandu, le nombre d'appels explose. Chez Uber, les demandes adressées aux agents ont été multipliées par 9,4 entre février et août 2026, et la dépense s'est à peu près stabilisée depuis avril. L'entreprise dit y être parvenue en choisissant, travail par travail, le modèle le plus économique parmi ceux qui réussissent ses propres épreuves, et en évitant à l'agent les détours inutiles.⁶ D'où cette règle : **ne payez pas deux fois la même réflexion.** Ce qu'un modèle puissant a compris une fois doit devenir une règle écrite, un programme, un contrôle. Son meilleur emploi est de construire l'étape qui permettra de ne plus l'appeler.

Changez aussi d'unité. Le prix d'une demande ne renseigne sur rien, puisqu'un dossier peut en exiger une ou cinquante. Pierre Matuchet recommande de suivre le coût d'une tâche aboutie, et je le rejoins.⁷ Additionnez les appels, les tentatives manquées, la relecture et les reprises, puis divisez par le nombre de dossiers réellement clos. Un modèle bon marché qui échoue souvent peut alors se révéler le plus cher de tous.

Trois lignes manquent donc à presque tous les dossiers.

- **La vérification**, en minutes par cas, multipliées par le nombre de cas.
- **Les erreurs qui passeront**, avec leur coût. Vous connaissez leur fréquence depuis le chapitre 8.
- **L'entretien** des règles, des sources et des cas de référence, chaque année, pour toujours.

Ajoutez une vieille loi. En 1865, l'économiste William Stanley Jevons remarquait que des machines plus économes en charbon n'en faisaient pas brûler moins. Elles en faisaient brûler plus, parce que l'on s'en servait partout.⁸ Votre facture d'IA suivra peut-être le même chemin.

## La courbe qui descend d'abord {.unnumbered}
Même tenus avec rigueur, les comptes seront d'abord mauvais. Attendez-vous-y.

Des économistes ont donné un nom à ce creux : la courbe en J. Une technologie de portée générale exige des investissements que la comptabilité ne voit pas, comme de nouveaux processus, des savoir-faire, une organisation. Leur coût est immédiat, leur forme insaisissable, leur rendement différé.⁹ Dans l'industrie américaine, les entreprises qui ont adopté l'IA ont bien commencé par y perdre.¹⁰

Prévenez donc votre conseil. Un creux annoncé est un investissement. Un creux découvert est un échec. Et la courbe en J a un défaut, que tout financier a repéré : au fond du creux, rien ne distingue un J d'un simple L. D'où l'importance des signaux du dernier chapitre.

## La colonne qui manque {.unnumbered}
Un directeur financier attentif conclura de tout cela qu'il est urgent d'attendre. Le chapitre 5 lui a répondu : on économise surtout sur le modèle, qui pèse le moins, et l'on perd ce qui s'apprend. Le dossier, lui, n'en dit rien.

Je demande donc que tout dossier comporte une colonne de plus : *si nous ne faisons rien pendant deux ans*. Elle ne sera pas précise. Elle sera moins fausse que le zéro que l'on y met aujourd'hui, car personne ne l'écrit et tout le monde le lit.

## Ce que vos concurrents achètent aussi {.unnumbered}
Vient l'objection la plus sérieuse. Vos concurrents ont accès aux mêmes modèles, chez les mêmes fournisseurs, avec les mêmes consultants. Si tous gagnent 10 %, les prix baissent d'autant, et le client empoche la différence.

L'argument est juste, et il déplace la question. L'investissement ne procure pas une rente, mais le droit de rester dans la partie. La formule enthousiasme moins en réunion ; elle résiste mieux à la première revue de résultats.

Subsiste-t-il un avantage durable ? Je ne le discerne que dans ce qui ne s'achète pas. Votre historique, que personne d'autre ne possède. Votre mémoire mise en ordre, qui prend du temps et non de l'argent. Vos corrections accumulées. L'étude de Tania Babina et de ses collègues, citée au chapitre 5, le suggère aussi : les gains suivent le savoir que chaque maison s'est forgé, non l'outil que toutes peuvent s'offrir. Kai-Fu Lee va plus loin : une entreprise dont les agents apprennent de chaque cas creuserait un écart impossible à combler.¹¹ Il a peut-être raison, là où le problème est assez profond pour que l'on continue d'apprendre longtemps. Trier des courriels n'en fait pas partie.

Vous voyez où cela mène. Ce qui vous distingue est précisément ce que vous devez garder. **Confier à un tiers la mémoire de l'entreprise, c'est louer à d'autres la seule chose qu'ils ne pouvaient pas acheter.** L'argument de la souveraineté et celui du compte de résultat n'en font qu'un.

## Du capital changé en travail {.unnumbered}
Une idée circule chez les investisseurs : le travail deviendrait une dépense que l'on allume et que l'on éteint. Elad Gil la résume ainsi : l'argent achète des jetons, les jetons de l'intelligence, donc le capital se change en travail.¹² La formule séduira des directeurs financiers, et le fisc peut les y encourager : des économistes soutiennent que la fiscalité américaine favorise la machine au détriment du salarié, au point de pousser à automatiser plus qu'il ne serait efficace.¹³ Je ne connais pas l'équivalent français, mais l'on devine la question : qui financera la protection sociale, si une partie du travail ne cotise plus ?

La formule omet surtout que ce travail-là est sans mémoire, sans responsabilité, et suspendu au bon vouloir du fournisseur. Des heures s'achètent. Une équipe, non.

## Un filtre et une promesse {.unnumbered}
Comment trier une liste de vingt projets ? Lee propose un test que j'adopte volontiers : si le projet réussit, quel chiffre présenté aux actionnaires va bouger, de combien, et quand ?¹¹ Une réponse claire, on continue. Une réponse floue, on retravaille. Pas de réponse, on arrête.

J'ajoute une question dans l'autre sens. Au lieu de demander au responsable combien il *espère* gagner, donnez-lui le montant qu'il *faut* gagner pour que l'affaire vaille la peine, tous coûts compris. Demandez-lui s'il s'y engage. L'exercice supprime d'un coup la moitié des prévisions, et la moitié des projets.

![](../figures/figure-14.png){width=100% fig-alt="Schéma décrit dans le texte"}

Un dernier mot sur les dépenses communes. La mémoire, la sécurité, les outils partagés servent à tous les projets. Chargez-les sur le premier, il ne sera jamais rentable. Oubliez-les, vous aurez vingt projets rentables et une entreprise en déficit. Suivez-les à part, et surveillez un seul chiffre : le cinquième projet coûte-t-il nettement moins cher que le premier ? Sinon, vous n'avez rien construit de commun.

## Et si je me trompais ? {.unnumbered}
Le directeur financier de Verdal a lu ce chapitre avec plaisir. Il a trois remarques.

**« Vous voulez tout compter, et moi, je sais que tout ne se compte pas. »** Un travail moins pénible, un client mieux écouté, une erreur médicale évitée. C'est vrai. Mais on peut le dire : « nous faisons ceci pour la qualité, voici ce que cela coûte, nous l'acceptons ». C'est une décision. Déguiser cette décision en économie est un mensonge que l'on paiera.

**« Si j'exige un chiffre, je tue les idées neuves. »** En partie. Gardez une petite enveloppe pour les essais dont on ignore le rendement, plafonnée et datée. L'ennui commence quand tout le budget finit dans cette enveloppe.

**« Vos études regardent en arrière. »** Il a raison. Celle du Danemark porte sur les premiers assistants, non sur des agents. Les chiffres peuvent changer vite. Je le souhaite. En attendant, c'est à ceux qui annoncent la rupture d'en apporter la trace dans les comptes.

## À essayer lundi {.unnumbered}
Reprenez le dernier dossier d'IA approuvé. Cherchez trois nombres : le coût annuel de fonctionnement, le temps de vérification par cas, la destination des heures gagnées. Refaites la division.

Si le résultat vous gêne, vous êtes la première personne à l'avoir calculé.

---

### Notes {.unnumbered}
1. Exemple construit. 1 400 000 / 600 000 ≈ 2,33 ans, soit 28 mois ; 1 400 000 / (600 000 − 550 000) = 28 ans. Sans actualisation.
2. National Audit Office, *Shared service centres*, communiqué du 20 mai 2016. Des économies plus importantes, 484 millions de livres au total, restaient prévues pour 2023-2024. Antérieur à l'IA générative.
3. Anders Humlum et Emilie Vestergaard, *Still Waters, Rapid Currents: Early Labor Market Transformation under Generative AI*, NBER, document de travail 33777, 2025, version révisée ; paru d'abord sous le titre *Large Language Models, Small Labor Market Effects*. Résumé consulté.
4. METR, étude de 2025, arXiv 2507.09089, et mise au point du 24 février 2026. Les nouvelles estimations vont dans le sens d'un gain, avec une marge d'erreur qui inclut l'absence d'effet et une sélection des participants que METR juge trop forte pour conclure.
5. METR, enquête publiée le 11 mai 2026, menée de février à avril. Échantillon de convenance, réponses déclaratives, biais de sélection reconnu par les auteurs.
6. Uber, *Running a Software Factory Efficiently at Uber Scale*, blog technique, 2026. Chiffres de l'entreprise ; à modèle constant, coût par session en baisse de 52 % depuis son sommet de juin. Sur le réemploi de décisions déjà prises, voir aussi Yuhua Jiang et al., *HarnessMinusMinus*, arXiv 2610.32813, octobre 2026.
7. Pierre Matuchet, *Révolution IA*, 2ᵉ édition, 2026, « La fiche de l'agent », grille publiée en ligne, où ce coût figure parmi les indicateurs. Le mode de calcul proposé ici est le mien.
8. William Stanley Jevons, *The Coal Question*, Macmillan, 1865.
9. Erik Brynjolfsson, Daniel Rock et Chad Syverson, « The Productivity J-Curve: How Intangibles Complement General Purpose Technologies », *American Economic Journal: Macroeconomics*, vol. 13, n° 1, 2021, p. 333-372.
10. Kristina McElheran, Mu-Jeung Yang, Zachary Kroff et Erik Brynjolfsson, *The Rise of Industrial AI in America*, US Census Bureau, CES-WP-25-27, 2025. IA industrielle, antérieure pour l'essentiel aux modèles génératifs.
11. Kai-Fu Lee, *AI Native*, Crown Currency, 2026.
12. Elad Gil, « AI 10X in 2027 », 17 décembre 2026.
13. Daron Acemoglu, Andrea Manera et Pascual Restrepo, « Does the US Tax Code Favor Automation? », *Brookings Papers on Economic Activity*, 2020, NBER 27052. États-Unis uniquement.
