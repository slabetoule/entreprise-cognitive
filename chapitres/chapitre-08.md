# 8. Quand la machine hésite {.unnumbered}
*Comment décider sans certitude ?*

Un assureur a voulu savoir si ses experts étaient d'accord entre eux. On a donné les mêmes dossiers à plusieurs souscripteurs, des professionnels chargés de fixer le prix d'un contrat, puis on a comparé leurs réponses. Les dirigeants s'attendaient à un écart d'environ 10 %. L'écart médian était de 55 %.¹

Le prix proposé à un client dépendait donc, pour une bonne part, de la personne sur le bureau de laquelle son dossier était tombé. Rien ne l'avait signalé, car aucun dossier n'avait jamais été traité deux fois. Pourquoi l'aurait-on fait ?

Je pense à cette histoire chaque fois qu'on me dit : « Nous ne pouvons pas confier cela à une IA, elle ne répond pas toujours la même chose. » Elle varie, en effet. Nous aussi. À cette différence près qu'avec elle, la variation se compte.

On dira qu'il ne s'agit que d'argent. Des juristes ont étudié les demandes d'asile aux États-Unis. Au tribunal de Miami, un demandeur colombien avait 5 % de chances d'obtenir gain de cause devant un juge, et 88 % devant un autre, dans le même bâtiment.² Contrairement à ceux de l'assureur, les dossiers n'étaient pas identiques. Mais il est difficile d'attribuer tout l'écart à cette différence.

## Une machine qui ne se répète pas {.unnumbered}
Nous avons grandi avec des logiciels dociles. Une même saisie produit un même résultat, et tout écart signale une panne. Un modèle de langage obéit à une autre logique. Des ingénieurs ont posé mille fois la même question à un modèle réglé pour être le plus constant possible. Ils ont obtenu quatre-vingts textes différents.³ La cause était dans la mécanique du serveur, dont la charge modifiait légèrement les calculs.

Cette variation peut être réduite, sans disparaître partout, et l'essentiel n'est pas là. Imaginez un système qui répète invariablement la même erreur : parfaitement stable, et parfaitement nuisible.

La bonne question n'est donc pas « comment obtenir une machine certaine ? ». Elle est : **comment prendre une décision solide avec un avis qui ne l'est pas toujours ?** Médecins, juges et chefs d'équipe y répondent chaque jour, munis de règles, de seconds avis et d'une signature.

## Le modèle propose, la règle décide {.unnumbered}
Ce chapitre repose sur un principe. On ne demande pas au modèle de décider. On lui demande une proposition, puis on applique une règle écrite à l'avance, qui dit quoi en faire. Trois issues sont possibles : on exécute, on transmet à une personne, ou on refuse.

Revenons au remboursement de Verdal. Le modèle lit le courrier, retrouve la commande et propose d'accepter. Un contrôle ordinaire, sans intelligence artificielle, vérifie que la commande existe, que le délai est respecté, que le montant est le bon. La règle dit : si tout concorde et que le montant est inférieur à tant, on paie ; à la moindre discordance, une personne examine.

Le modèle peut hésiter, se tromper, changer de version. La règle, elle, ne varie pas. Elle est lisible, elle porte un nom et une date, et l'on peut la discuter. L'incertitude subsiste, mais confinée dans une enceinte qui, elle, est certaine.

## Combien vaut une erreur ? {.unnumbered}
Reste à fixer la limite. À partir de quel niveau de fiabilité laisse-t-on passer sans relire ? Beaucoup d'entreprises abandonnent cette question aux informaticiens, comme un simple réglage. Elle relève pourtant de l'argent et de la responsabilité.

Supposons qu'une relecture coûte 8 euros et qu'une erreur en coûte 60. Relire tous les dossiers pour éviter une erreur sur cent serait absurde : on dépenserait 800 euros pour en sauver 60. Le calcul s'inverse quand la machine se trompe souvent. L'équilibre se situe ici autour de 87 % de bonnes réponses. Au-dessus, relire coûte plus que cela ne rapporte. Si l'erreur coûte 800 euros, il faut atteindre 99 %.⁴

Ces chiffres sont inventés pour l'exemple. Le raisonnement, lui, vaut partout, et il a deux conséquences.

La première est qu'il n'existe pas de « bon taux de fiabilité de l'IA ». Il en existe un par décision. Réclamer 99 % partout prive de gains faciles ; se contenter de 90 % partout mène à l'accident.

La seconde est que tout ne se convertit pas en euros. Refuser un crédit, écarter une candidature, couper une ligne dont dépend un hôpital : ici, le calcul ne suffit plus, et l'on garde une personne dans la décision même quand la machine est excellente. Le seuil dit ce qui est rentable. Il ne dit pas ce qui est acceptable.

## Trois façons de se rassurer à tort {.unnumbered}
**« Elle répond toujours pareil. »** La constance n'est pas l'exactitude. Nous venons de le voir.

**« Trois modèles sont d'accord. »** L'idée est séduisante : on demande plusieurs avis et l'on suit la majorité. Mais les modèles ont lu à peu près les mêmes textes. Sur un grand jeu de questions, quand deux d'entre eux se trompaient, ils donnaient la même mauvaise réponse six fois sur dix.⁵ Leur désaccord alerte utilement. Leur accord ne prouve rien. La vérification exige mieux qu'un modèle de plus : un calcul, une source, un fait.

**« Zéro erreur pendant les tests. »** Sur cent cas sans faute, on peut seulement conclure que le taux d'erreur est probablement inférieur à 3 %. À dix mille dossiers par mois, cela laisse la place à trois cents erreurs. Pour descendre sous une erreur sur mille, il faudrait environ trois mille cas sans faute.⁶ Aucun pilote n'en voit autant. Verdal, elle, en avait réuni cinquante. Cinquante succès sur cinquante laissent encore la place à une erreur sur dix-sept. La confiance ne s'obtient donc pas au laboratoire.

## La confiance se gagne en service {.unnumbered}
Elle s'acquiert comme avec une personne. Nul n'accorde la signature à une recrue dès le premier matin, ni ne la maintient deux ans en observation. On lui confie un travail, on relit, on espace la relecture, on élargit le périmètre. Une faute grave, et l'on revient en arrière.

Je propose quatre paliers.

| Palier | Ce que fait la machine | Ce que fait l'humain | Ce qui autorise à monter |
|---|---|---|---|
| **1. L'ombre** | Elle traite les vrais dossiers, sans effet | Il travaille comme avant, puis on compare | Elle s'accorde avec l'équipe autant que les membres de l'équipe entre eux |
| **2. La proposition** | Elle propose | Il valide chaque cas, et en conteste | Les erreurs sont connues, le seuil est fixé et signé |
| **3. L'exécution bornée** | Elle agit seule sur les cas simples et annulables | Il traite les cas transmis et contrôle un échantillon | Les résultats tiennent dans la durée, la reprise à la main a été essayée |
| **4. La délégation** | Elle tient le flux courant | Il fixe les règles, traite l'exception, peut tout arrêter | Rien n'est acquis : le contrôle continue |

Trois remarques sur cette échelle.

**Le contrôle humain ne diminue pas, il se déplace.** Au deuxième palier, on contrôle des dossiers. Au quatrième, on contrôle une règle, des écarts et des tendances. Ce métier différent, plus exigeant, réclame une préparation. Le chapitre 9 montre ce qu'il en coûte de la négliger.

**On monte décision par décision.** Une entreprise n'est pas « au palier 3 ». Ses remboursements de moins de cinquante euros y sont peut-être, ses litiges sont au deuxième, et certaines décisions ne dépasseront jamais le deuxième. Voilà pourquoi tout déléguer d'un coup n'a pas de sens : ce serait appliquer à toutes les décisions la confiance que quelques-unes seulement ont méritée.

**On doit pouvoir redescendre.** Le retour au palier inférieur est décidé d'avance, avec un seuil, et ne demande pas de réunion. Une confiance que l'on ne sait pas retirer porte un autre nom : la dépendance.

Chaque palier a aussi une date. Une décision qui reste un an dans l'ombre n'est pas prudente, elle est abandonnée. À l'échéance, on monte, on corrige ou l'on arrête.

## Et quand le modèle change ? {.unnumbered}
Les fournisseurs remplacent leurs modèles sans cesse. Faut-il tout recommencer à chaque fois ? Telle est la crainte des entreprises prisonnières de l'expérimentation sans fin.

L'enceinte apporte la réponse. Ce que vous avez construit autour du modèle demeure intact : vos cas de référence, vos contrôles, votre seuil, vos paliers. Le nouveau venu passe l'examen que l'ancien avait réussi. S'il réussit, il prend la place après un bref passage dans l'ombre. S'il échoue, vous gardez l'ancien tant qu'il est disponible, ou vous redescendez d'un palier.

L'examinateur vieillit, lui aussi. Chez Netflix, une IA juge les textes qu'une autre rédige pour expliquer une recommandation, par centaines de milliers chaque semaine. L'entreprise ne tient pas ce juge pour acquis : des personnes notent environ trois cents cas par semaine, et une procédure prévoit de régler de nouveau le juge si son avis s'éloigne trop du leur.⁷ Un contrôle automatique laissé sans contrôle est une opinion de plus.

La première mise en service est longue parce qu'il faut écrire l'examen. Les suivantes sont courtes parce qu'il existe. Maîtriser son intelligence revient, au fond, à pouvoir changer d'élève sans perdre l'école.

## Qui a décidé ? {.unnumbered}
Un jour, quelque chose tournera mal, et quelqu'un posera la question. Il y a une réponse interdite : « c'est le système ».

Si le cas a été traité automatiquement, la personne qui a fixé la règle a décidé. Si le cas a été transmis, celle qui a tranché a décidé. Un nom existe toujours. S'il reste introuvable, l'IA n'y est pour rien : personne n'avait accepté de répondre.

Le droit européen va dans ce sens. Lorsqu'une décision a des effets juridiques ou importants sur une personne, le RGPD limite le recours à un traitement entièrement automatisé. En 2023, la Cour de justice de l'Union européenne a jugé que l'établissement d'un score pouvait déjà constituer une telle décision, si son destinataire s'y fie de manière déterminante.⁸ J'en tire une leçon qui dépasse le droit : un humain qui approuve sans regarder ne décide pas. Il prête son nom.

La trace doit donc être conservée. Redemander à la machine ce qu'elle a répondu le mois dernier ne prouve rien, puisqu'elle peut répondre autre chose. On conserve ce qu'elle a proposé, la règle en vigueur, et le nom de la personne.

## Et si je me trompais ? {.unnumbered}
**Les modèles deviendront peut-être si fiables que tout cela paraîtra excessif.** Leur progression est rapide. Mais les seuils que je propose s'y adaptent tout seuls : un meilleur modèle monte plus vite. Si l'échelle devenait inutile, on le verrait dans les chiffres, et l'on n'aurait perdu qu'un peu de papier.

**Mesurer peut coûter plus que décider.** C'est exact pour les petites décisions rares. Pour elles, inutile de bâtir une enceinte : gardez une personne, ou acceptez l'erreur. Cette méthode vaut pour ce qui se répète ou pour ce qui compte.

**Les paliers peuvent servir d'alibi.** On peut s'y installer comme on s'installait dans les pilotes. De tous les risques, je prends celui-ci le plus au sérieux ; d'où la date et le responsable attachés à chaque palier.

## À essayer lundi {.unnumbered}
Choisissez une décision que votre équipe prend plusieurs fois par semaine. Prenez cinq dossiers déjà traités, effacez la réponse, et donnez-les à trois collègues, séparément. Comparez.

S'ils sont d'accord, vous tenez votre règle : écrivez-la. S'ils ne le sont pas, vous venez de faire une découverte importante sur votre entreprise, et aucune IA n'y est pour rien.

---

### Notes {.unnumbered}
1. Audit rapporté dans Daniel Kahneman, Olivier Sibony et Cass R. Sunstein, *Noise*, 2021, d'après la recension de Theodore Kinni, *strategy+business*, 19 mai 2021. Un seul assureur ; la valeur ne se transpose pas à d'autres métiers.
2. Jaya Ramji-Nogales, Andrew I. Schoenholtz et Philip G. Schrag, « Refugee Roulette: Disparities in Asylum Adjudication », *Stanford Law Review*, vol. 60, n° 2, 2007, p. 295. Données de janvier 2000 à août 2004.
3. Horace He et Thinking Machines Lab, *Defeating Nondeterminism in LLM Inference*, septembre 2025. L'essai montre aussi qu'un moteur modifié rend les mille réponses identiques, au prix d'un calcul plus lent.
4. Exemple construit par l'auteur. Règle : exécuter sans relire si la probabilité de bonne réponse dépasse 1 − C / L, où C est le coût de la relecture et L celui de l'erreur. On suppose ici un relecteur qui détecte toutes les erreurs ; s'il n'en détecte qu'une part d, le seuil devient 1 − C / (d × L).
5. Elliot Myunghoon Kim, Avi Garg, Kenny Peng et Nikhil Garg, *Correlated Errors in Large Language Models*, ICML 2025. Environ 60 % des cas, contre un tiers attendu au hasard, sur des questions à choix multiples.
6. Calcul statistique à 95 % de confiance, pour des cas indépendants et représentatifs. Pour cinquante cas sans faute, la borne est d'environ 5,8 %.
7. Emma Yanyang Kong et al., *The Lifecycle of LLM-as-a-Judge for Large-Scale Recommendation Explanations*, arXiv 2608.18300, août 2026. Retour d'expérience de l'entreprise sur son propre système. Le nouveau réglage est prévu, mais n'avait pas encore été déclenché en service quand l'article a été écrit.
8. Cour de justice de l'Union européenne, 7 décembre 2023, *SCHUFA Holding (Scoring)*, C-634/21 ; article 22 du règlement (UE) 2016/679 (RGPD), qui prévoit des exceptions. Formulation contrôlée sur le dispositif de l'arrêt ; relecture par un juriste conseillée.
