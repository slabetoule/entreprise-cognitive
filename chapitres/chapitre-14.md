# 14. La mémoire de l'entreprise {.unnumbered}
*Que faut-il vraiment construire ?*

Une nouvelle recrue arrive lundi. Brillante, elle a lu tout ce qui a été publié sur votre métier. Mais elle ne connaît ni vos clients, ni vos produits, ni l'histoire de la panne de mars. Elle ignore que le mot « urgent » revêt chez vous deux sens distincts. Et chaque soir efface tout ce qu'elle a appris.

Tel est le résultat lorsque vous branchez le meilleur modèle du monde sur votre entreprise. À chaque question, il réclame qu'on lui apporte les documents nécessaires. La technique la plus répandue porte un nom depuis 2020, la génération augmentée par la recherche.¹

On passe beaucoup de temps à choisir la recrue. On en passe peu à préparer ce qu'on lui mettra entre les mains le lundi suivant, ni le mardi, quand elle aura tout oublié.

## Trois étages, trois horloges {.unnumbered}
Votre informatique se présente comme un inventaire : quatre cents applications, chacune avec son propriétaire, son budget, son âge. Cette liste ne dit rien de l'origine de la valeur. Regardons plutôt un bâtiment de trois étages, où le temps ne passe pas à la même vitesse.

**Au rez-de-chaussée, les registres.** La comptabilité, les contrats, les commandes, le stock. C'est la vérité officielle. Elle change en années. Elle a été achetée cher, elle fonctionne, et je vous conseille de ne pas commencer par elle. Le chapitre suivant dira comment y venir, une fonction après l'autre.

**Au dernier étage, les outils d'action.** Les assistants, les agents, les écrans. Ils changent en semaines. Mieux vaut s'accoutumer à les jeter.

**Entre les deux, la mémoire.** C'est l'étage qui permet à une machine, ou à une personne, de demander : que savons-nous de ce client, est-ce à jour, d'où cela vient-il, et ai-je le droit de le voir ?

Geoffrey Moore distinguait déjà, au début des années 2010, les systèmes qui enregistrent et ceux qui servent la relation.² L'IA révèle qu'il manquait un étage. La plupart des entreprises ont un rez-de-chaussée solide, une terrasse encombrée et, entre les deux, un escalier de secours fait d'exports et de tableurs.

![](../figures/figure-09.png){width=73% fig-alt="Schéma décrit dans le texte"}

**S'il ne fallait construire qu'une chose, ce serait l'étage du milieu.** Les deux autres s'achètent.

## Ce que doit savoir faire une mémoire {.unnumbered}
On incrimine d'ordinaire la qualité des données, et l'on engage un grand nettoyage, souvent sans fin. Imparfaites mais bien présentées, elles suffisent la plupart du temps ; parfaites mais inaccessibles, elles ne servent à rien.

Quatre qualités l'emportent sur la propreté.

**Elle sait qui demande.** Ce qu'un conseiller n'a pas le droit de voir, l'agent qui travaille pour lui ne doit pas le voir non plus. Le contrôle s'exerce avant la recherche. Si l'on cherche partout, puis que l'on filtre, il est trop tard : le modèle a lu le document interdit, et il en laissera passer quelque chose dans son résumé.

**Elle date ce qu'elle affirme.** Une information vieille de trois jours peut être excellente ou dangereuse. L'important est de le savoir.

**Elle cite ses sources.** Une réponse sans origine n'est pas vérifiable. Et l'on ne garde pas longtemps confiance en quelqu'un qui répond toujours « je l'ai lu quelque part ».

**Elle distingue ce qui fait foi.** Le contrat signé, et non le brouillon. La version en vigueur, et non celle qu'elle a remplacée. Cette dernière qualité est la plus ardue des quatre, et la seule qu'un modèle ne devinera pas.

## Commencer par six mots {.unnumbered}
Avant de garnir une mémoire, encore faut-il s'accorder sur les mots.

Prenez « client ». Au commerce, c'est une société. À la facturation, un compte. Au support, la personne qui appelle. Tant que ces trois définitions habitent trois bâtiments, on s'en accommode. Le jour où un agent doit les rapprocher, il se trompe avec assurance.

Choisissez donc une demi-douzaine d'objets, sans plus : client, produit, contrat, incident, décision, personne responsable. Écrivez ce que chacun signifie et comment ils se relient. L'éditeur Notion, dans un guide de 2026, donne le même conseil de commencer petit.³ Et regardez d'abord si votre métier ne l'a pas déjà fait, comme les télécommunications, qui partagent un modèle d'information depuis des années.⁴ Une norme ennuyeuse que l'on n'a pas eu à inventer est un cadeau.

N'attendez pas une définition unique, elle peut demander des années. Écrivez les trois sens, la correspondance entre eux, et le nom de celui qui tranche.

« Décision » figure dans la liste à dessein. On conserve les contrats, les factures, les courriels, rarement les raisons. Or la question la plus fréquente dans une entreprise est peut-être : « pourquoi fait-on comme cela ? » Les développeurs de logiciels ont une pratique que l'on peut leur emprunter : une page par décision importante, avec le contexte, le choix et ses conséquences.⁵ On ne l'efface jamais. On en écrit une autre qui la remplace.

## Cette carte a un nom {.unnumbered}
Des mots définis, des liens entre eux, quelques règles : les spécialistes appellent cela une **ontologie**. Le terme vient de la philosophie, où il désigne l'étude de ce qui existe. L'informatique l'a repris au début des années 1990, dans un sens plus modeste : le vocabulaire partagé d'un domaine, avec ses objets et leurs relations.⁶ Le mot intimide, l'idée est limpide : une réponse écrite à la question « de quoi parle-t-on ici, et qu'est-ce qui dépend de quoi ? »

![](../figures/figure-10.png){width=100% fig-alt="Schéma décrit dans le texte"}

Un exemple en montre la portée. Un boîtier de Verdal tombe en panne. Une recherche dans les documents retrouve les courriels qui parlent de boîtiers. La carte, elle, se parcourt : de l'incident au boîtier, du boîtier à sa série, de la série aux autres clients équipés, de ces clients à leurs contrats. Au chapitre 3, ce chemin n'existait pas, et les achats ont renouvelé le contrat du fournisseur. Une entreprise cognitive a besoin de cette carte : c'est par elle que ce qu'un service apprend en atteint un autre. **La recherche trouve ce qui se ressemble. L'ontologie trouve ce qui est lié.** Elle porte aussi des règles qu'un modèle ne peut pas deviner : un contrat n'a qu'un payeur, un incident clos a une cause, une décision a un nom.

L'effet se mesure. En 2023, trois chercheurs ont posé à un modèle des questions de gestion sur une base de données d'assurance. En l'interrogeant directement, il répondait juste 16 fois sur 100. Avec une ontologie et la même base présentée comme un réseau d'objets reliés, 54 fois.⁷ C'est trois fois mieux, et c'est encore loin de suffire. La carte seconde la machine, sans dispenser de l'examen du chapitre 8.

Beaucoup de ces projets, sachez-le, échouent. Une responsable de Thoughtworks en donne trois raisons : les spécialistes de la méthode ne connaissent pas le métier, on veut tout décrire avant de rien livrer, et l'entreprise change plus vite que sa carte.⁸ L'institut cartographique britannique, l'Ordnance Survey, avait cherché un remède dès 2008 : un anglais simplifié, pour que les gens du métier écrivent la carte eux-mêmes, un spécialiste à leur côté.⁹ L'IA rend l'idée beaucoup plus facile à suivre. Que les métiers écrivent, oui. Que chacun modifie sans trace, non : une définition se change comme une règle, avec une date, une raison et une signature.

D'où mes six mots. Ils sont une ontologie, la plus petite qui serve. N'ajoutez le septième que le jour où une vraie question le réclame. Sur le dessin, le produit s'appelle boîtier, et le septième mot est la série : c'est la panne qui l'a rendue nécessaire.

Des fournisseurs proposent de dessiner cette carte pour vous, dans leur outil. Faites-vous aider, mais gardez le dessin, dans un format que d'autres savent lire. Définir à votre place ce qu'est un client, c'est déjà un peu décider à votre place. Une ontologie louée est un jugement loué.

## Tout copier au même endroit ? {.unnumbered}
Une solution séduit par son évidence : verser toutes les données dans un réservoir unique, un « cerveau d'entreprise ». L'avantage est réel, car un agent qui consulte dix systèmes a dix occasions d'échouer. Mais chaque copie est une donnée de plus à protéger, à mettre à jour, à effacer un jour, et ses droits d'accès s'éloignent doucement de ceux de l'original.

La sensibilité des données offre un bon critère. Ce qui est public ou banal se copie. Ce qui est sensible se consulte à la source. Ce qui est critique ne bouge pas. Et n'oubliez pas les journaux des agents, qui contiennent des morceaux de tout ce qu'ils ont lu : placer les données dans un coffre et leurs traces chez un tiers revient à fermer la porte en laissant les photocopies sur le trottoir.

## La mémoire se fane {.unnumbered}
On inaugure une base de connaissances. Six mois plus tard, beaucoup de fiches sont périmées, et la machine les récite avec le même aplomb que les autres. Une réponse fausse accompagnée d'une source est pire qu'une absence de réponse, parce qu'on la croit.

Le mal s'aggrave quand la machine rédige elle-même les fiches. Zhu Xiumei et Chen Liuyang, dans la *Tsinghua Management Review*, décrivent l'engrenage : une erreur bien tournée entre dans la base, y devient une connaissance officielle, puis nourrit les réponses suivantes.¹⁰ Leur remède est de bon sens. Le contrôle se fait à l'entrée, et il se gradue : un expert valide ce qui engage un client, la conformité ou la stratégie ; le reste passe plus librement.

Notre cerveau a rencontré le problème avant nous. Deux neuroscientifiques, Blake Richards et Paul Frankland, soutiennent que la mémoire n'a pas pour but de conserver le passé, mais d'aider à décider. Oublier y contribue, en faisant ressortir l'essentiel.¹¹ Une entreprise n'est pas un cerveau, mais la comparaison suggère une question rarement inscrite au cahier des charges : **que doit-on oublier, et qui décide de ce qui ne s'oubliera jamais ?** Un tarif de 2023 doit cesser de servir. L'allergie d'un patient, jamais, même si la fiche dort depuis dix ans.

Une mémoire parfaite ne serait d'ailleurs pas un cadeau. Une Américaine, que les chercheurs ont désignée par les initiales AJ, se rappelait presque chaque journée de sa vie depuis l'adolescence. Elle décrivait ce souvenir continu comme un fardeau épuisant, et avait été une élève moyenne.¹² Tout retenir n'équivaut pas à savoir.

Les entreprises connaissent la même peine. Au milieu des années 1980, Intel ne détenait plus que 2 à 3 % du marché des mémoires vives, et une seule de ses huit usines en produisait encore. Beaucoup de ses dirigeants y voyaient pourtant toujours une entreprise de mémoires, conviction qu'Andy Grove, l'un d'eux, a comparée à un dogme religieux.¹³ Les usines avaient oublié avant la direction.

Les machines, elles, n'oublient que si on le leur demande. En 2003, le courtier américain Knight Capital cesse d'utiliser une fonction de son logiciel de Bourse, mais la laisse en place. Le 1ᵉʳ août 2012, une mise à jour est mal installée sur un serveur parmi huit, et la vieille fonction se réveille. En quarante-cinq minutes, elle fait perdre plus de 460 millions de dollars.¹⁴ Aucune IA n'était en cause. Mais une règle abandonnée que nul n'a retirée sommeille de la même façon dans la mémoire d'un agent.

Oublier est aussi une obligation. Le droit européen interdit de conserver des données personnelles plus longtemps que nécessaire, et il permet à chacun, sous conditions, d'en demander l'effacement.¹⁵ Le jour où un client l'exerce, saurez-vous dire tout ce que vos agents ont retenu de lui, et où ?

Nous avons un avantage sur le cerveau : pouvoir conserver la version antérieure, avec sa date et la raison du changement. Oublier une règle, c'est donc la retirer de l'usage, et non de l'histoire. Seules les données personnelles doivent pouvoir disparaître définitivement.

Une mémoire est un jardin. Chaque document a un propriétaire et une date de révision. Des agents peuvent repérer les contradictions et les fiches orphelines ; c'est l'un de leurs meilleurs emplois. Des chercheurs de Google ont montré que de petits modèles, munis d'un savoir remis en ordre au fil du travail, dépassaient parfois des modèles bien plus gros qui n'en avaient pas.¹⁶ L'ordre compense une partie de la puissance que l'on loue. Mais quelqu'un doit trancher quand deux fiches se contredisent, et ce désaccord est souvent une découverte.

## Le vrai test {.unnumbered}
Comment vérifier que l'étage du milieu vous appartient ? Par une question brutale. Si demain vous deviez changer à la fois de modèle, d'agents et de plateforme, que vous resterait-il ?

S'il vous reste vos définitions, vos règles, vos sources, vos cas de référence et l'historique de vos décisions, dans un format qu'un autre peut lire, cet étage est à vous. Le reste est de l'équipement. Le droit européen vous aide un peu : le règlement sur les données facilite le changement de fournisseur de services en nuage, et les frais de changement de fournisseur doivent disparaître en janvier 2027.¹⁷ La loi peut vous rendre vos fichiers. Elle ne peut pas vous rendre une logique que vous n'aviez jamais écrite.

## Troisième maîtrise : votre savoir {.unnumbered}
Le test qui précède est aussi celui de la troisième question : **votre savoir est-il écrit, et lisible sans le fournisseur ?**

On y échoue de deux manières. Tantôt le savoir n'est pas écrit, et il s'en va avec Nadia. Tantôt il l'est, mais dans l'outil d'un autre, et il disparaît avec le contrat. La seconde trompe mieux, parce que tout semble en ordre.

Les deux auteurs chinois cités plus haut en signalent une troisième, plus discrète encore. À leurs yeux, être souverain sur son savoir ne consiste pas seulement à empêcher les fuites. Il faut aussi maîtriser la manière dont ce savoir se forme, évolue et sert. Or un modèle n'est pas neutre : il retient ce qui lui paraît important, et propose l'interprétation qui lui paraît raisonnable.¹⁰ Vos fiches peuvent donc rester chez vous, parfaitement lisibles, tandis que leur sens se décide ailleurs. Les cas de référence du chapitre 8 servent aussi à cela : vérifier que la machine comprend vos règles comme vous.

Des quatre maîtrises, celle-ci est la seule que les années rendent plus précieuse. Les modèles vieillissent, les outils se jettent. Une règle bien tenue, corrigée cent fois, vaut plus que le jour où on l'a écrite.

## Et si je me trompais ? {.unnumbered}
**Les modèles auront peut-être bientôt leur propre mémoire.** Ils lisent déjà des volumes énormes d'un seul coup et retiennent d'une conversation à l'autre. Tout leur donner n'a pourtant pas toujours réussi : une étude de 2023 a montré que les modèles d'alors exploitaient mal ce qui se trouvait au milieu d'un long texte.¹⁸ Supposons ce défaut corrigé.

Il en restera un autre : ces mémoires savent mal oublier. Un agent chargé de dossiers médicaux réussissait 13 % des tâches quand il gardait tout, soit environ 2 400 expériences, et 42 % avec 250 souvenirs triés.¹⁹ Une autre équipe a vérifié si des assistants remarquent qu'un souvenir n'est plus valable. Le meilleur y parvenait 55 fois sur 100.²⁰ Une troisième a cherché les cas où il aurait fallu laisser un souvenir de côté : quand la mémoire contenait une opinion de l'utilisateur, les modèles finissaient presque toujours par s'y ranger.²¹

Pourquoi bâtir un étage, alors ? Parce qu'il faut quelqu'un pour décider de ce qui s'efface, et que cette décision est la vôtre. Une mémoire logée chez le fournisseur du modèle est la définition même de la location : vous n'y choisissez ni ce qui reste, ni ce qui part. Plus elle sera bonne, plus il faudra y penser.

**Ce travail pourrait être une cathédrale de plus.** L'informatique est pleine de référentiels grandioses et vides. D'où la demi-douzaine de mots, et l'ordre que je propose : un seul métier, une seule question, une mémoire juste assez grande pour y répondre.

**Les petites entreprises n'ont pas d'étages.** C'est leur chance. Un dossier bien rangé, une page de définitions, un responsable : leur mémoire tient dans une réunion. Qu'elles la tiennent avant de grandir.

## À essayer lundi {.unnumbered}
Choisissez la question que l'on pose le plus souvent dans votre service. Cherchez-en la réponse comme si vous arriviez aujourd'hui. Combien d'endroits ouvrez-vous ? Combien se contredisent ? À qui finissez-vous par téléphoner ?

Cette personne est votre mémoire. Prenez soin d'elle, et commencez à écrire.

---

### Notes {.unnumbered}
1. Patrick Lewis et al., « Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks », *NeurIPS*, 2020, arXiv 2005.11401.
2. Geoffrey A. Moore, *Systems of Engagement and the Future of Enterprise IT*, AIIM, 2011, d'après une présentation d'Okta, 2013. Le découpage en trois étages en est une adaptation. Les deux notions sont reprises dans une présentation d'AIIM de 2011, qui confirme la distinction.
3. Notion Labs, *A New Shape for Work*, 2026. Document d'éditeur : idée reprise, chiffres écartés.
4. TM Forum, *GB922 Information Framework (SID)*, version 22.0.
5. Michael Nygard, « Documenting Architecture Decisions », blog de Cognitect, novembre 2011.
6. Thomas R. Gruber, « A Translation Approach to Portable Ontology Specifications », *Knowledge Acquisition*, vol. 5, n° 2, 1993, p. 199-220. Définition résumée.
7. Juan Sequeda, Dean Allemang et Bryon Jacob, *A Benchmark to Understand the Role of Knowledge Graphs on Large Language Model's Accuracy for Question Answering on Enterprise SQL Databases*, arXiv 2311.07509, 2023. Un seul modèle, GPT-4, et un seul domaine. Une suite de 2024, dont les auteurs travaillent chez data.world, éditeur d'un catalogue de données, atteint 72,55 % en faisant vérifier les requêtes par l'ontologie (arXiv 2405.11706).
8. Nimisha Asthagiri, billet sur l'échec et l'utilité des ontologies, blog de Thoughtworks, 17 juin 2026. Avis d'une société de conseil.
9. Glen Hart, Martina Johnson et Catherine Dolbear, « Rabbit: Developing a Control Natural Language for Authoring Ontologies », *ESWC 2008*, Springer, p. 348-360. Les auteurs travaillent pour l'organisme. Test de compréhension auprès de 223 étudiants : 13 phrases sur 31 comprises par au moins les trois quarts d'entre eux.
10. Zhu Xiumei et Chen Liuyang, article de la *Tsinghua Management Review* (清华管理评论) sur les quatre risques de la gestion des connaissances à l'heure des grands modèles, repris par *Huxiu* le 27 octobre 2026. En chinois, lu en traduction. Réflexion conceptuelle, sans enquête propre.
11. Blake A. Richards et Paul W. Frankland, « The Persistence and Transience of Memory », *Neuron*, vol. 94, n° 6, 2017, p. 1071-1084. Cadre théorique. La référence, l'exemple de l'allergie et la remarque sur la version d'avant viennent de Marie-Ange Lozes, *Comment le cerveau mémorise*, épisode 1, 25 novembre 2026, document communiqué à l'auteur. Sur l'oubli comme processus « indispensable au bon fonctionnement de la mémoire » : Inserm, dossier *Mémoire*, avec Francis Eustache, mis à jour le 13 mai 2025.
12. Elizabeth S. Parker, Larry Cahill et James L. McGaugh, « A Case of Unusual Autobiographical Remembering », *Neurocase*, vol. 12, 2006, p. 35-49. Un seul cas ; AJ disait aussi trouver du réconfort dans ses souvenirs.
13. Robert A. Burgelman, « Fading Memories: A Process Theory of Strategic Business Exit in Dynamic Environments », *Administrative Science Quarterly*, vol. 39, n° 1, 1994, p. 24-56 (résumé consulté) ; Stanford Graduate School of Business, « What Do You Do When Industry Dynamics Fundamentally Change? », juin 1996, pour la part de marché ; Andrew S. Grove, *Only the Paranoid Survive*, 1996, d'après des extraits et un résumé en ligne. Témoignage d'un dirigeant sur sa propre décision.
14. Securities and Exchange Commission, *In the Matter of Knight Capital Americas LLC*, 16 octobre 2013, et communiqué 2013-222. Knight a payé 12 millions de dollars sans admettre ni contester les faits. L'autorité retient plusieurs causes, dont l'absence de tests, de relecture du déploiement et de réaction aux alertes : le code oublié n'explique pas tout.
15. Règlement (UE) 2016/679 (RGPD), article 5, paragraphe 1, point e, et article 17. L'effacement connaît des exceptions, notamment les obligations légales de conservation.
16. Liyan Tang et al., *WikiSkill: Compiling Agent Experience into Persistent Knowledge for Skill Evolution*, arXiv 2608.27454, août 2026. Prépublication d'un fournisseur de modèles, sur des bancs d'essai.
17. Règlement (UE) 2023/2854 sur les données (*Data Act*), chapitre VI ; analyse de Thiébaut Devergranne, mars 2026. Le prix du service jusqu'au terme du contrat et des pénalités de résiliation anticipée restent possibles (*TechRadar*, 2026). Pour deux services utilisés en parallèle, le fournisseur peut encore répercuter le coût réel des sorties de données (article 34).
18. Nelson F. Liu et al., « Lost in the Middle: How Language Models Use Long Contexts », *Transactions of the Association for Computational Linguistics*, vol. 12, 2024, arXiv 2307.03172. Résultat sur des modèles de 2023.
19. Zidi Xiong et al., *How Memory Management Impacts LLM Agents*, arXiv 2505.16067, 2025, publié à la conférence ACL 2026. Résultats de l'agent EHRAgent : 13,05 % avec 2 411 souvenirs, 42,34 % avec 248. L'essentiel du gain vient du tri à l'entrée (38,5 % avec 1 012 souvenirs) ; l'élagage ajoute le reste. Le tri à l'entrée compare les réponses à la solution connue, un luxe rare en entreprise. Petit modèle de 2024 ; selon les tâches, l'élagage aide moins ou pas du tout.
20. Hanxiang Chao et al., *STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?*, arXiv 2605.06527, mai 2026. 400 scénarios, exactitude de 55,2 % pour le meilleur modèle évalué. Prépublication, résumé consulté.
21. Sidharth Pulipaka et al., *PersistBench: When Should Long-Term Memories Be Forgotten by LLMs?*, arXiv 2602.01146, version de juin 2026. Dix-huit modèles ; taux d'échec médians de 53 % et 97 %, sur des cas conçus pour provoquer l'erreur, comptée dès qu'elle survient une fois sur trois essais. Des modèles d'Anthropic figurent parmi les modèles testés, et échouent aussi.
