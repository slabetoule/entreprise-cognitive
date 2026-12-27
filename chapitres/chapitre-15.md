# 15. Refaire l'informatique sans tout casser {.unnumbered}
*Que faire de ce qui existe déjà ?*

Un week-end d'avril 2018, la banque britannique TSB change d'informatique. Cinq millions de clients passent d'une plateforme à l'autre. Les données arrivent intactes. C'est la plateforme qui ne tient pas : elle tombe en panne aussitôt, et toutes les agences sont touchées. Le retour à la normale attendra décembre. La banque versera 32,7 millions de livres de dédommagements, et ses autorités de tutelle lui infligeront 48,65 millions d'amende.¹

Le cabinet chargé de l'enquête s'est arrêté sur une décision prise bien plus tôt : tout basculer en une fois. Selon lui, la banque n'avait pas examiné si c'était la bonne méthode, ni ce qu'elle risquait, et le conseil n'en avait pas vraiment débattu.² TSB conteste une partie du rapport.

Une décision s'était glissée là, inaperçue. Ce point seul retient mon attention. Le chapitre précédent a dit ce qu'il fallait construire, l'étage de la mémoire. Celui-ci demande comment le poser dans une maison habitée, sans couper l'eau.

## On ne remplace pas, on entoure {.unnumbered}
L'IA donne une nouvelle jeunesse à un vieux rêve, celui du grand remplacement. Puisque les machines écrivent du code, disent certains, réécrivons tout. De toutes les erreurs évoquées dans ce chapitre, elle me paraît la plus coûteuse. L'écriture du code n'a jamais été l'étape la plus longue. Retrouver pourquoi l'ancien se comportait ainsi l'est bien plus, et vos équipes l'ont souvent oublié.

Le consultant Martin Fowler a proposé en 2004 une autre image, prise à une plante.³ Certains figuiers germent dans un arbre, descendent autour du tronc, prennent racine, et un jour l'arbre au centre a disparu. On fait de même avec un système : on lui pose une façade, on déplace une fonction derrière elle, puis une autre. À chaque étape, l'ensemble fonctionne. Et l'on peut s'interrompre en chemin sans avoir rien perdu.

![](../figures/figure-11.png){width=100% fig-alt="Schéma décrit dans le texte"}

La dernière case est la plus négligée. Une fonction que l'on n'éteint pas attend son heure, comme celle de Knight Capital au chapitre précédent.

## Lire n'est pas agir {.unnumbered}
Venons-en à vos vieux systèmes. La mémoire permet de les contourner pour lire : on installe devant eux une façade propre. Elle ne permet pas de les contourner pour agir. Si le logiciel de gestion n'offre aucun moyen sûr d'enregistrer une modification, et surtout de l'annuler, aucun agent n'y travaillera jamais, si intelligent soit-il.

Votre dette informatique peut donc se regarder autrement. On la mesure d'habitude en années et en coût d'entretien. Mesurez-la en autonomie perdue : jusqu'à quel palier du chapitre 8 ce système permet-il de monter ? Vous découvrirez peut-être que votre logiciel le plus vétuste ne gêne personne, tandis qu'un autre, assez récent, entrave trois métiers.

Une mise en garde. N'inscrivez pas la modernisation de ce système au budget de l'IA. Légitimes l'un et l'autre, ces deux projets échouent dès qu'on les marie, chacun attendant l'autre.

## Un pays sans grand réservoir {.unnumbered}
Peut-on relier des centaines de systèmes sans tout verser dans un seul ? Un pays le fait depuis un quart de siècle.

Au tournant des années 2000, l'Estonie veut que ses administrations se parlent. Elle ne construit pas de base centrale. Chaque registre reste chez son responsable. Entre eux, elle installe une couche d'échange, X-tee. L'entrée exige un agrément. La lecture d'une donnée requiert en outre l'accord de son détenteur. Tout est chiffré, chaque demande laisse une trace, et les traces sont enchaînées de façon que l'on ne puisse pas en effacer une discrètement.⁴ L'administration estonienne donne un exemple : contrôler une voiture demandait trois policiers et vingt minutes, il suffit d'un policier et de deux secondes.⁵

L'administration estonienne parle ici de son propre ouvrage, et un petit pays parti de peu n'est pas un grand groupe chargé de quarante ans d'histoire. Mais le principe tient en quatre lignes. Un propriétaire par donnée. Une prise commune. Une permission par usage. Une trace par lecture. **Ils n'ont pas centralisé les données. Ils ont centralisé la manière de les demander.** C'était pour des guichets. On ne dessinerait pas autrement une informatique faite pour des agents.

## Que deviennent les applications ? {.unnumbered}
On lit que les applications vont disparaître. Elles réunissaient trois choses : un écran, des règles, des données. L'écran peut désormais être fabriqué à la demande, ou absent. Les règles gagnent à sortir du logiciel pour devenir lisibles et discutables. Les données restent dans les registres.

L'application se défait donc, partiellement, lentement et inégalement. Une facturation qui fonctionne n'a aucune raison de devenir une conversation. Ce qui bouge, c'est tout ce qui consistait à ouvrir cinq écrans pour rapprocher cinq informations. Dans une entreprise de services, c'est une part importante des journées.

N'espérez pas non plus que ce nouvel ensemble soit mieux ordonné que vous. Melvin Conway l'avait écrit en 1968 : une organisation qui conçoit un système produit une copie de sa propre structure de communication.⁶ Si trois services ne se parlent pas, vous aurez trois mémoires. Verdal en a six, une par usage. On ne saurait mieux dépeindre son programme.

Fred Cavazza parle, pour désigner la couche qui coordonnera tout cela, d'un « système d'exploitation agentique ».⁷ L'expression est bonne si elle désigne une fonction : donner une identité aux agents, distribuer les droits, suivre ce qu'ils font. Elle devient dangereuse si elle désigne un produit unique, car vous confieriez alors à un seul fournisseur la mémoire, les règles et la coordination. Le modèle se remplace. Le système qui relie tout ne se remplace pas : il détient l'historique de votre façon de travailler. **C'est là, et non dans le modèle, que l'on se fait enfermer.** Différez ce choix jusqu'à ce que vous ayez vu un premier cas tourner pour de vrai.

## Que devient la DSI ? {.unnumbered}
Reste l'équipe elle-même, jusqu'ici au service des demandes d'autrui. On lui soumettait un besoin ; elle rendait un devis et une date. Ce guichet se vide. Un service peut désormais fabriquer son agent en une semaine, sans prévenir.

Il ne s'en prive pas. Dans une enquête de juillet 2026 auprès de 685 directeurs informatiques, 84 % reconnaissaient que les salariés créent des agents et des applications plus vite que l'on ne peut les encadrer. Un autre résultat inquiète plus encore. À la question de savoir qui est responsable d'un agent défaillant, les réponses se partageaient presque également : une équipe commune, l'informatique centrale, l'équipe données, la sécurité.⁸ Une responsabilité partagée entre quatre n'appartient plus à personne.

## Le SaaS avait déjà raconté cette histoire {.unnumbered}
Tout remettre aux métiers : l'idée paraît neuve, et vos équipes informatiques l'ont pourtant déjà vécue. Quand les logiciels sont devenus des abonnements en ligne, le fameux SaaS, un directeur commercial a pu acheter son outil avec une carte bancaire, sans serveur, sans projet et sans demander. Le nuage a prolongé le mouvement : quelques clics suffisaient pour ouvrir une machine.

Dès 2011, le Cigref, qui réunit les grandes entreprises françaises utilisatrices du numérique, décrivait la scène. Des éditeurs courtisaient directement les directions métiers sans se soucier de l'intégration, et les projets pouvaient y perdre des mois, parfois des années.⁹ Douze ans plus tard, le Clusif, l'association française de la sécurité numérique, en dressait encore le bilan : abonnements réglés en note de frais, services découverts le jour où l'on en perd l'accès, coûts que nul ne maîtrise. Il ne blâmait pas les seuls métiers. Une DSI trop lente, sans catalogue, aux procédures décourageantes, avait sa part.¹⁰

On en est sorti par un compromis, non par une victoire. Les métiers ont gardé le choix de leurs outils. La DSI a cessé de tout fabriquer pour fournir ce qui les relie : une identité unique, des connexions, un catalogue, des contrats négociés une fois pour tous. **La même histoire recommence avec les agents, et l'on en connaît déjà la fin.** Autant s'épargner les dix années du milieu.

Une différence, toutefois, interdit de recopier la solution telle quelle. Un logiciel en ligne rangeait vos données ailleurs. Un agent, lui, agit et prend part à la décision. L'abonnement oublié coûtait de l'argent ; l'agent oublié continue de répondre à vos clients.

La tentation est de reprendre le contrôle en interdisant. Le chapitre 2 a montré le peu que l'on y gagne. Je propose un autre partage.

**Les métiers construisent ce qui leur ressemble.** L'étape, la règle, l'écran. Ils en répondent.

**La DSI construit ce que tous partagent.** L'étage de la mémoire, l'identité des agents, les droits, les budgets, les traces, les prises par lesquelles on lit et l'on écrit dans les registres. Les informaticiens parlent d'*enablers* : des briques prêtes à l'emploi, qui permettent aux autres d'avancer sans repartir de zéro. Elle fixe peu de règles, et celles-là ne se discutent pas.

**Elle tient l'épreuve.** Aucun agent n'entre en service sans avoir passé ses cas de référence. Le métier écrit les cas. La DSI fait passer l'examen, et le refait à chaque changement de modèle.

**Elle valide ce qui se partage et ce qui se signe.** Quand un agent né dans un service en intéresse trois autres, elle décide s'il devient un service commun, avec un responsable, un niveau de qualité et un budget. Et aucun contrat d'IA ne part à la signature sans sa lecture, aux côtés des achats et des juristes. Cinq lignes l'intéressent : à qui appartiennent les consignes, les règles et les traces ; où vont les données ; quel préavis avant un changement de modèle ; comment on sort, et en combien de temps ; ce que coûte un usage multiplié par dix. Elle dispose de quelques jours pour répondre, faute de quoi la carte bancaire reprendra du service.

De grands groupes français s'organisent ainsi. Un rapport du Cigref de décembre 2026, conduit par les directeurs informatiques de Vinci et de LVMH, recommande un environnement commun, ouvert et réversible, un registre, et un responsable désigné pour chaque agent. La DSI y est décrite comme celle qui facilite, sans devenir un goulet d'étranglement. Chez Veolia, une plateforme partagée compte quelque 40 000 utilisateurs quotidiens, et une place de marché interne permet de reprendre l'agent d'un collègue plutôt que d'en refaire un.¹¹ Le rapport s'appuie sur ce que ces groupes disent d'eux-mêmes, sans publier de gains chiffrés. L'orientation, elle, est nette.

Le budget de la DSI se transforme du même mouvement. Il finançait des projets, voués à s'achever ; il doit désormais financer un commun, qui s'entretient. Aucun métier ne réclamera cette ligne, puisqu'elle profite à tous. La direction générale doit donc la défendre elle-même. Et si l'informatique n'est jugée que sur ses coûts, elle suivra l'incitation : elle louera tout, y compris ce qu'il fallait garder.

Les gens changent aussi. Il faudra moins de monde pour écrire du code sur commande, et beaucoup plus pour relier, évaluer, exploiter et arrêter au bon moment. Selon une autre enquête, 89 % des directeurs informatiques se disent plus responsables de la refonte du travail que de l'infrastructure elle-même.¹² L'ambition peut faire sourire. Mais s'ils ont raison, ils méritent un siège là où se décide l'organisation, et la question adressée à tous les autres : de quel résultat répondent-ils ?

Chez Verdal, la DSI a découvert le sixième usage en recevant une facture.

## Dans quel ordre ? {.unnumbered}
Un directeur informatique qui a lu jusqu'ici demande par où commencer lundi, avec le budget de l'an dernier. Voici ma réponse.

1. **Une question, un métier.** Choisissez celle que l'on pose le plus. Elle vous dira quels registres il faut savoir lire. Trois ou quatre, rarement plus.
2. **Une façade en lecture** devant ceux-là, avec les droits de la personne qui demande.
3. **Une seule action**, la plus fréquente, avec son bouton d'annulation. C'est ici que l'on quitte la démonstration.
4. **Les prises communes**, tirées de ce premier cas et non dessinées d'avance : identité, budget, trace.
5. **Quelque chose que l'on éteint.** Un rapport, un export, un écran. Si rien ne s'éteint après un an, vous n'avez pas refait votre informatique. Vous en avez ajouté une.

À dessein, aucune de ces étapes n'exige d'avoir choisi le modèle, ni la plateforme. Le modèle se branche à la fin, et se débranche.

## Et si je me trompais ? {.unnumbered}
**À force d'entourer, on ne remplace jamais.** Je le crains plus que tout. Une façade élégante peut cacher vingt ans de plus un système devenu incompréhensible. D'où la cinquième étape, et l'idée de compter les extinctions autant que les mises en service.

**L'IA réécrira peut-être les vieux systèmes en un mois.** Elle progresse vite dans ce domaine. Si elle y parvient, il faudra quand même prouver que le nouveau fait ce que faisait l'ancien. Seuls des cas dont on connaît la réponse le permettent. Ceux qui les auront écrits basculeront les premiers.

**Laisser les métiers construire, c'est refaire le désordre des tableurs.** C'est possible. L'épisode du SaaS l'a montré. Je réponds par les prises communes, par l'examen et par la relecture des contrats, non par l'interdiction. Un tableur ne passait aucun examen. Un agent doit en passer un.

## À essayer lundi {.unnumbered}
Demandez à votre DSI la liste de ce qui a été éteint depuis un an. Pas remplacé, pas modernisé : éteint.

Si la liste est vide, choisissez ensemble la première ligne.

---

### Notes {.unnumbered}
1. Financial Conduct Authority, communiqué du 20 décembre 2022. Amende totale des deux autorités, après une remise de 30 % pour règlement amiable. La banque comptait 5,2 millions de clients.
2. Rapport du cabinet Slaughter and May, novembre 2019, d'après *ITPro*. TSB met en avant une erreur de configuration entre deux centres de données qui auraient dû être identiques.
3. Martin Fowler, « StranglerFigApplication », martinfowler.com, 29 juin 2004.
4. Autorité estonienne des systèmes d'information (RIA), *Introduction of X-tee*, page mise à jour le 16 novembre 2022. Projet engagé vers 1998, mis en service au début des années 2000.
5. Fiche estonienne de la Commission européenne sur X-Road, *Interoperable Europe*. Chiffre fourni par la police et les garde-frontières, sans mesure indépendante.
6. Melvin E. Conway, « How Do Committees Invent? », *Datamation*, avril 1968.
7. Fred Cavazza, « La transformation agentique des entreprises requiert un système d'exploitation agentique », 7 décembre 2026. Voir aussi, côté éditeurs, ServiceNow, *AI Passport*, communiqué du 15 octobre 2026, sur l'identité des agents.
8. Dataiku et The Harris Poll, *Global AI Confessions Report: CIO Edition*, 24 septembre 2026, d'après *The Next Web*. 685 directeurs informatiques de huit pays, dont la France, interrogés en juillet. Enquête commandée par un éditeur qui vend la supervision des agents.
9. Cigref, *Le SaaS dans le SI de l'entreprise. La vision des grandes entreprises*, octobre 2011, p. 4. Le rapport observait déjà que le rôle de la DSI évoluait vers l'assemblage de services et le pilotage des contrats (p. 18).
10. Clusif, *Shadow IT à l'ère du cloud*, mars 2023.
11. Cigref, *Déploiement des IA agentiques à l'échelle*, décembre 2026, d'après *IT Social*, 10 décembre, et *IT for Business*, 17 décembre 2026. Une quarantaine de participants.
12. Thoughtworks, *Global CIO Survey 2026*. 3 200 directeurs informatiques. Enquête déclarative d'une société de conseil et de développement.
