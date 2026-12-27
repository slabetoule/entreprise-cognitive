# 7. Trois manières de décider {.unnumbered}
*Que peut-on confier à une machine ?*

Un client de Verdal demande le remboursement d'un abonnement d'entretien. Trois questions se posent, et on les traite d'habitude comme une seule.

A-t-il droit à ce remboursement ? Le contrat répond, au jour près. Sa réclamation est-elle fondée, alors que le dossier est confus ? Il faut juger. Doit-on faire un geste, même s'il n'a droit à rien, parce qu'il est client depuis vingt ans ? Il faut choisir ce que l'on veut être.

Même client, même courrier, trois décisions de nature différente. Les confier toutes à la même machine serait une erreur. Les confier toutes à la même personne en est une autre, à laquelle l'usage nous a rendus aveugles.

## Le prix d'un regard {.unnumbered}
Un détour s'impose : pourquoi nos entreprises décident-elles comme elles le font ?

Herbert Simon, prix Nobel d'économie, a consacré une partie de son œuvre à une idée simple : nous ne cherchons pas la meilleure décision, nous en cherchons une assez bonne, parce que réfléchir coûte.¹ Les entreprises ont suivi la même pente. Faute de temps pour examiner chaque dossier, elles se sont dotées de grilles, de barèmes, de seuils. Tel geste commercial pour tel type de client. Telle priorité pour telle panne.

Nul n'a jamais tenu ces grilles pour justes. Elles étaient économiques : l'écart entre la règle et la bonne décision coûtait moins que l'examen du cas.

L'IA renverse ce calcul. Rassembler l'historique, vérifier les pièces, rédiger une proposition : ce qui prenait une heure prend quelques secondes. Des milliers de décisions que l'on prenait à la louche peuvent soudain être prises une par une. Le véritable gisement réside là, dans les décisions que l'on renonçait à prendre, bien plus que dans les tâches que l'on supprime.

Mais la grille rendait un second service, que l'on oublie de regretter : elle réservait à tous un traitement identique. Y renoncer oblige à prouver autrement que l'on ne favorise personne. Nous y reviendrons.

## Réglée, jugée, arbitrée {.unnumbered}
Je propose de ranger toute décision dans l'une de ces trois familles.

| | Réglée | Jugée | Arbitrée |
|---|---|---|---|
| **Ce qui la caractérise** | Il existe une réponse exacte | Il existe une meilleure réponse, qui dépend du contexte | Plusieurs réponses se défendent, selon les préférences |
| **Exemple** | Ce client a-t-il droit à la garantie ? | D'où vient cette panne ? | Faut-il sacrifier la marge ou la satisfaction ? |
| **Qui décide** | Un programme ordinaire | Un humain assisté, ou une machine surveillée | Une personne, qui en répond |
| **L'erreur typique** | Y mettre une IA | Croire qu'elle est réglée | Croire que c'est un calcul |

**La décision réglée** n'a pas besoin d'intelligence artificielle. Un calcul de droits, un seuil légal, un barème publié : un programme classique donne la bonne réponse à chaque fois, pour presque rien. Y placer un modèle introduit le doute où régnait la certitude. L'erreur, de surcroît, se plaide : le client a le contrat en main.

**La décision jugée** est le terrain de l'IA. Deux bons professionnels, avec le même dossier, arriveraient le plus souvent à la même conclusion, sans pouvoir la démontrer. Presque tout le gain s'y concentre. La qualité y est aussi la plus malaisée à mesurer, ce qui explique que l'on ait si longtemps préféré détourner le regard.

**La décision arbitrée** ne se délègue pas. Je n'invoque aucun principe sacré. Une machine cherche à atteindre un objectif qu'on lui a donné ; or arbitrer, c'est choisir entre des objectifs. Elle ne peut pas calculer ce que vous n'avez pas encore décidé de vouloir.

Une préférence écrite, chiffrée et signée devient une règle, que la machine peut appliquer dans ses limites. L'arbitrage n'a pas disparu : il a eu lieu une fois, en amont, et il se révise.

## Les trois questions {.unnumbered}
Pour ranger une décision, posez trois questions dans cet ordre.

*Un auditeur pourrait-il dire quelle est la bonne réponse ?* Si oui, elle est réglée. Arrêtez-vous là, et écrivez un programme.

*Deux experts, avec le même dossier, répondraient-ils la même chose ?* Si oui, elle est jugée.

*S'ils ne sont pas d'accord, est-ce sur un fait ou sur une préférence ?* Sur un fait, elle reste jugée, et il manque une information. Sur une préférence, elle est arbitrée, et il manque un responsable.

La troisième question est la plus utile. Bien des réunions s'éternisent parce que l'on réclame une donnée supplémentaire pour trancher un désaccord de valeurs. Aucun tableau de bord ne dira s'il vaut mieux gagner moins ou servir mieux.

## Deux erreurs de tri, grandeur nature {.unnumbered}
Se tromper de famille coûte cher, et de deux façons.

L'entreprise américaine Zillow doit une partie de sa réputation à un calcul : l'estimation automatique du prix des maisons. Elle finit par s'en servir pour acheter. Elle propose un prix, acquiert, rénove, revend. En novembre 2021, elle arrête tout. Son dirigeant reconnaît que l'imprévisibilité des prix dépasse de loin ce que l'on avait anticipé. L'entreprise déprécie son stock de 304 millions de dollars en un trimestre, et se sépare d'un quart de ses salariés.² Estimer ce que vaudra une maison dans six mois est une décision jugée, où le doute demeure. On l'avait conduite à la cadence d'une décision réglée.

La seconde histoire se passe en Angleterre, à l'été 2020. Les examens de fin d'études sont annulés. Le régulateur calcule les notes au moyen d'un modèle, à partir du classement établi par les enseignants et des résultats passés de chaque établissement. Le ministre a demandé d'éviter que les notes ne s'envolent. Le modèle obéit : il abaisse 39 % de celles que les enseignants avaient proposées. Quatre jours après la publication, devant la colère des élèves, on y renonce.³

Ce modèle n'était pas en panne. Il exécutait un choix : protéger la valeur du diplôme, quitte à léser des élèves particuliers. Ce choix se défend, le choix inverse aussi. C'était une décision arbitrée, déguisée en calcul. **Dans le premier cas, on avait oublié le doute. Dans le second, on avait caché la préférence.**

## Une quatrième question, pour régler l'allure {.unnumbered}
Les trois questions disent qui décide. Une autre dit à quelle vitesse : *peut-on revenir en arrière ?*

Jeff Bezos, le fondateur d'Amazon, distinguait en 2016 deux sortes de portes. Les unes ne s'ouvrent que dans un sens : on les franchit lentement, après avoir consulté. Les autres s'ouvrent dans les deux sens : si l'on s'est trompé, on repasse. Il ajoutait que les grandes entreprises finissent par traiter toutes les portes comme les premières, et qu'elles y perdent leur capacité d'inventer.⁴

L'image est juste, et l'IA oblige à la compléter. Rembourser un client par erreur se rattrape. Refuser par erreur des milliers de remboursements avant que quelqu'un ne s'en aperçoive ne se rattrape plus tout à fait : l'argent se rend, la confiance moins bien. Une porte à double sens, franchie dix mille fois par jour, finit par se bloquer. **La réversibilité se juge donc à l'échelle du flux, et non du dossier.** Avant de confier une décision réversible à une machine, demandez combien d'erreurs elle aura commises au moment où vous les verrez.

## Et dans la salle du comité ? {.unnumbered}
Ce tri, pensez-vous peut-être, concerne les dossiers des autres. Appliquons-le aux vôtres.

Au premier mois, le comité de Verdal devait choisir le premier travail à confier à l'IA. Deux candidats. Les réclamations, que tout le monde voit. Ou les postes de transformation, dont on aimerait prévoir les pannes avant l'hiver, et qui n'attirent aucun regard. On a débattu une heure, puis suivi le meilleur orateur.

Reprenons cette décision en la découpant.

- **Ce qui est réglé.** Faut-il consulter les représentants du personnel ? A-t-on le droit d'employer ces données ? Des textes répondent. On vérifie avant la réunion, et on n'en débat pas.
- **Ce qui est jugé.** Combien de dossiers, combien de pannes, quel délai aujourd'hui, quelle part évitable ? Deux spécialistes honnêtes tomberaient à peu près d'accord. Une IA peut les aider à préparer le dossier.
- **Ce qui est arbitré.** Préfère-t-on un succès visible et rapide, ou un hiver plus sûr dans deux ans ? Aucun chiffre ne tranche. C'est la direction générale qui choisit ce qu'elle veut être, et qui le signe.

Le comité avait mélangé les trois. Il a donc cherché des chiffres pour une question de préférence, et exprimé des préférences sur une question de droit. La bonne réponse n'était pas forcément l'autre. Les réclamations pouvaient être un excellent choix. Mais personne n'a pu dire, un an plus tard, pourquoi on les avait choisies.

Je conseille donc à tout comité une page par décision importante, avec ces trois rubriques, et une ligne finale : *ce qui nous ferait changer d'avis*. Investir, acheter, renoncer : la page est la même. La seconde annexe en donne le modèle, rempli pour Verdal.

## Le consensus n'est pas un avis {.unnumbered}
On me répond parfois que les modèles sont devenus excellents dans l'arbitrage, puisqu'ils présentent si bien le pour et le contre. Cette aisance m'inquiète justement.

Un modèle a appris dans ce qui a déjà été écrit, puis on l'a entraîné à donner des réponses acceptables. On peut craindre qu'il ne penche vers le consensus. Deux chercheurs, à Londres et à Exeter, ont fait écrire de courtes histoires à près de trois cents personnes. Les histoires nées d'une idée fournie par l'IA étaient jugées un peu meilleures. Elles se ressemblaient aussi plus que les autres. Chacun y gagnait, et l'ensemble y perdait en variété.⁵ Or nul n'attend d'un dirigeant qu'il restitue l'opinion moyenne. Sa valeur commence où elle s'épuise.

L'IA conserve un rôle précieux dans ces décisions, pourvu qu'on lui assigne une autre place. Demandez-lui de plaider contre votre idée. Faites défendre trois positions par trois agents, dont un chargé de trouver ce qui cloche. Faites-lui écrire ce qui devrait arriver si vous avez raison, rangez la feuille, et relisez-la dans trois mois. **Elle instruit le dossier et prépare le bilan. Elle ne rend pas la décision.**

## La décision change de place {.unnumbered}
Quand on sépare ces trois familles, on voit la décision se déplacer.

Elle remonte vers l'amont. Le responsable qui validait quarante dossiers par jour décide désormais de la règle qui s'appliquera à quatre mille. Le métier n'est plus le même. Il s'agit de formuler des critères jusque-là tacites, et l'on découvre que deux collègues s'opposaient depuis dix ans à leur insu.

Elle descend vers le terrain. Un technicien qui dispose de l'historique complet tranche seul ce qu'il transmettait. Encore faut-il que sa délégation écrite le permette. Sinon il attendra une signature, avec la bonne réponse sous les yeux.

Elle laisse une trace. On sait quelle règle s'appliquait, quelle proposition a été faite, qui l'a suivie. Ce progrès emporte une obligation nouvelle, car ce qui peut être relu le sera un jour par un client ou par un juge.

L'économie de la décision a son vocabulaire et son marché : Gartner publie depuis le début de 2026 un classement des plateformes d'« intelligence décisionnelle ».⁶ Laissons-lui le mot. Aucune plateforme ne fera à votre place le tri en trois familles, parce qu'il oblige à énoncer sa volonté.

## Le temps perdu n'est pas où l'on croit {.unnumbered}
Toute décision a un coût, celui de l'examen, et un délai, celui de l'attente. On mesure scrupuleusement le premier et l'on néglige le second.

Imaginez un dossier dont l'analyse passe de deux heures à trois secondes, puis attend cinq jours une validation. Vous avez divisé le coût par mille et le délai par rien. Le client n'a rien vu.

C'est pourquoi je conseille de compter les jours avant de compter les euros. Suivez une décision du fait qui la déclenche jusqu'à l'acte qui en résulte, et marquez en rouge les moments où elle dort. Le rouge occupe d'ordinaire presque toute la ligne. Aucun modèle ne l'effacera. Une délégation bien écrite, si.

## Et l'égalité de traitement ? {.unnumbered}
Traiter chaque cas pour lui-même paraît plus juste. Rien ne le garantit. Une machine nourrie des décisions passées en absorbe aussi les injustices. Une base documentaire pauvre sur une région donne de moins bonnes réponses à ses habitants. Un seuil unique frappe différemment des populations différentes. Les organismes de normalisation insistent sur ce point : les biais viennent autant des humains et des institutions que des calculs.⁷

En France, une discrimination peut être indirecte et involontaire et rester une discrimination : c'est le résultat qui compte.⁸ Le Défenseur des droits et la CNIL ont appelé dès 2020 à une vigilance collective sur les algorithmes.⁹

Il n'existe pas de mesure unique de l'équité, et l'on démontre que plusieurs définitions raisonnables ne peuvent pas être satisfaites en même temps, sauf cas particuliers.¹⁰ « Notre système est équitable » ne veut donc rien dire tant qu'on n'a pas précisé de quelle égalité on parle. Choisir laquelle est une décision. Elle est arbitrée. Il lui faut un nom.

## Et si je me trompais ? {.unnumbered}
**La frontière entre juger et arbitrer est floue.** Beaucoup de décisions contiennent les deux. Qualifier une panne relève du jugement ; décider quel quartier réparer d'abord mêle des faits et des préférences. La réponse consiste à découper, comme dans l'exemple du remboursement. Si l'on ne parvient pas à découper, une personne décide.

**Les machines apprendront peut-être nos préférences.** On peut leur montrer mille arbitrages passés et les laisser en déduire notre ligne. Elles sauront alors ce que nous avons choisi hier. Une entreprise qui déléguerait ses arbitrages à son propre passé serait très cohérente, et ne changerait plus jamais d'avis.

**Des règles écrites peuvent rigidifier.** C'est un vrai danger. L'employé qui « voyait bien » qu'il fallait faire une exception doit garder ce pouvoir. Une bonne règle prévoit la porte par laquelle on en sort, et compte combien de fois on l'emprunte.

## À essayer lundi {.unnumbered}
Prenez l'ordre du jour de votre prochain comité. En face de chaque point, écrivez ce qui permettra de trancher : un texte, l'avis d'un spécialiste, ou une préférence.

Retirez les premiers, ils se vérifient avant la réunion. Envoyez les deuxièmes à ceux qui savent. Gardez les troisièmes, et écrivez un nom à côté. Votre réunion sera plus courte, et plus difficile.

---

### Notes {.unnumbered}
1. Herbert A. Simon, « A Behavioral Model of Rational Choice », *The Quarterly Journal of Economics*, vol. 69, n° 1, 1955, p. 99-118 ; *Administrative Behavior*, 1947.
2. Zillow Group, résultats du troisième trimestre 2021, 2 novembre 2021 (Securities and Exchange Commission). Le dirigeant invoque aussi la volatilité que l'activité aurait introduite dans les comptes. La lecture en termes de décision jugée est de l'auteur.
3. Ofqual, *Summer 2020 results analysis*, 17 décembre 2020, tableau 6 : 39,1 % des notes de *A level* abaissées par rapport à celles des établissements, 2,2 % relevées. Commission de l'éducation de la Chambre des communes, HC 812, 24 septembre 2020, sur les consignes du ministre. Retrait annoncé le 17 août 2020. Les notes proposées par les enseignants étaient, dans l'ensemble, plus généreuses que celles des années précédentes.
4. Amazon, lettre aux actionnaires pour l'exercice 2015, publiée en 2016 (Securities and Exchange Commission).
5. Anil R. Doshi (University College London) et Oliver P. Hauser (université d'Exeter), « Generative AI enhances individual creativity but reduces the collective diversity of novel content », *Science Advances*, vol. 10, n° 28, 2024. 293 auteurs, 600 lecteurs, récits de huit phrases ; la transposition aux décisions d'entreprise est de l'auteur.
6. Gartner, *Magic Quadrant for Decision Intelligence Platforms*, première édition, 26 janvier 2026, connue par le communiqué de SAS, l'un des éditeurs classés, du 5 février.
7. ISO/IEC TR 24027:2021, *Bias in AI systems and AI aided decision making* ; NIST, *Special Publication 1270, Towards a Standard for Identifying and Managing Bias in Artificial Intelligence*, mars 2022.
8. Code du travail, article L. 1132-1, dans le domaine de l'emploi ; Assemblée nationale, réponse à la question écrite n° 9017 sur les outils de tri des candidatures ; Éditions Tissot, *IA et recrutement : quelles obligations pour l'employeur ?*, 2026.
9. Défenseur des droits et CNIL, *Algorithmes : prévenir l'automatisation des discriminations*, 2020.
10. Jon Kleinberg, Sendhil Mullainathan et Manish Raghavan, « Inherent Trade-Offs in the Fair Determination of Risk Scores », 2016, arXiv 1609.05807 ; Alexandra Chouldechova, « Fair Prediction with Disparate Impact », *Big Data*, vol. 5, n° 2, 2017.
