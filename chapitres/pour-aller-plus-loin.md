# Pour aller plus loin. Le socle qui manque {.unnumbered}
*Les faits de ces pages datent de fin 2026 et vieilliront vite ; ils seront revus au fur et à mesure des mises à jour.*

La conclusion s'arrêtait à la porte de votre entreprise. Ces pages posent la question suivante, qui la dépasse : de quoi dépend encore une entreprise qui a tout fait comme il faut ?

Vous louez encore certains modèles, ceux dont la perte vous gênerait sans vous arrêter. Pour le reste, vous avez un relais chez vous. Descendez maintenant d'un étage. Sur quoi tourne ce relais ? Le modèle peut être français. Les processeurs, eux, sont américains et gravés à Taïwan. Vous avez gagné du temps, et ce temps est précieux : une machine installée ne s'éteint pas parce qu'une administration change d'avis. Mais il faudra un jour la remplacer.

Aucune entreprise ne réglera seule ce problème, qui est celui d'un continent. Garder un relais chez soi et louer le reste, ce que ce livre appelle l'hybride, est la bonne réponse d'aujourd'hui. Elle ne doit pas devenir une manière de s'installer dans la dépendance. L'objectif a un nom : une pile européenne complète, c'est-à-dire toutes les couches dont une IA a besoin pour fonctionner, de l'électricité jusqu'au modèle.

Le sujet mérite un livre entier, et j'y travaille. Il portera sur l'« IA factory », l'usine où se fabrique et s'exploite l'intelligence artificielle, et s'adressera aux directeurs des systèmes d'information. Il y sera question de matériel, de logiciel et de géopolitique. Les pages qui suivent s'en tiennent à ce qu'un dirigeant doit en savoir.

## Cinq étages, cinq états d'avancement {.unnumbered}
| Étage | Ce qui existe ou se prépare | Ce qui manque encore |
|---|---|---|
| **Énergie** | La France a exporté environ 100 térawattheures en 2025, et son électricité est décarbonée à 95 %.¹ | Les matières premières, uranium et métaux critiques, presque toutes importées. Et le raccordement : plus de 200 projets industriels de toute nature attendent une liaison à haute tension.¹ |
| **Centres de données** | Un appel d'offres européen pour sept « gigafactories » au plus, avec jusqu'à 10 milliards d'euros publics.² Un site de Mistral en service près de Paris.³ | Le temps. Les offres sont attendues le 30 décembre 2026 et le 4 février 2027, après report.² |
| **Matériel** | Un premier serveur associant un processeur de SiPearl et un accélérateur d'Axelera, annoncé en décembre 2026.⁴ | La puissance et la fabrication. Le processeur est gravé à Taïwan.⁵ |
| **Cloud** | Des offres qualifiées en France, et une proposition de règlement qui classerait les services selon quatre niveaux de souveraineté.⁶ | Le marché. La part des fournisseurs européens est passée d'environ 29 % en 2017 à 15 % en 2022.⁷ Le règlement n'est pas voté. |
| **Modèles** | Des modèles à poids ouverts de Mistral, parmi les meilleurs de leur catégorie (chapitre 17). | Le nombre d'acteurs : l'étage repose surtout sur une entreprise. L'apprentissage initial des plus récents a été mené avec Nvidia.⁸ |

Lu de haut en bas, ce tableau a la forme d'un creux. L'Europe est mieux placée aux deux extrémités, l'énergie et les modèles, qu'au milieu, où le matériel surtout la fragilise. Le site de Mistral le montre bien : il est en France, une entreprise française l'exploite, et ses processeurs viennent de Nvidia. La même entreprise a pourtant préentraîné près de Paris un modèle de mille milliards de paramètres.⁹ La brique la plus difficile à imaginer existe donc déjà.

Mieux placée ne veut pas dire à l'abri. Toutes énergies confondues, l'Union importe 57 % de ce qu'elle consomme.¹⁰ Son électricité est en meilleure posture, mais produire du courant n'est pas posséder de quoi le produire. En 2025, l'uranium naturel livré à ses centrales venait entièrement de l'étranger, dont près des trois quarts du Canada, du Kazakhstan et de la Russie.¹¹ Le vent et le soleil ne s'importent pas ; les métaux des éoliennes, des batteries et des réseaux, si. Pour dix matières premières critiques, la dépendance européenne est totale, et le raffinage des terres rares se fait surtout en Chine.¹²

Sous le premier étage, il y a donc un sous-sol, et l'Europe n'en possède qu'une faible part. Elle peut du moins y constituer des réserves. Ses électriciens gardent assez d'uranium pour recharger leurs réacteurs plus de trois fois en moyenne : c'est un relais, au sens où ce livre l'entend. Il n'abolit pas la dépendance, il donne le temps de décider.

**Une pile n'est souveraine qu'à hauteur de son étage le plus faible.** Un cloud européen rempli de puces étrangères protège vos données d'une curiosité étrangère. Il ne protège pas votre capacité de production.

## Par où commencer : le matériel {.unnumbered}
Dans ce tableau, l'étage le plus faible est aussi celui dont les autres dépendent. Sans processeurs, un centre de données est un bâtiment vide, un cloud n'a rien à louer, et un modèle ne tourne pas. Celui qui vend les puces garde donc une prise sur tout ce que l'on construit au-dessus.

Faut-il pour autant fabriquer en Europe des processeurs aussi puissants que ceux de Nvidia ? Pas pour commencer, car deux usages se confondent souvent. *Entraîner* un très grand modèle demande des milliers de processeurs, parmi les plus puissants du monde. *Utiliser* un modèle déjà entraîné en demande beaucoup moins, surtout s'il est de taille moyenne. Or c'est de ce second usage que vit une entreprise : trier, comparer, vérifier, rédiger. Un modèle moyen y suffit souvent, si elle lui apporte son propre savoir.

Des sociétés européennes savent concevoir des puces plus sobres pour cet usage-là. **L'Europe devrait donc commencer par les puces qui font tourner les modèles, avant celles qui les entraînent.** C'est un pari, et il peut être perdu. Les serveurs annoncés n'ont pas encore de mesures indépendantes publiées que je connaisse. Et concevoir une puce n'est pas la fabriquer : tant qu'elle est gravée à Taïwan, la moitié du chemin reste à faire.

## Ce qu'une entreprise peut faire {.unnumbered}
Une pile naît de commandes, non de discours. Cinq gestes sont à la portée d'une grande entreprise, et souvent d'une moyenne.

1. **Dresser la carte de ses cinq étages.** Pour chacun : qui fournit, avec quelles matières, sous quel droit, et combien de temps tiendriez-vous sans lui ?
2. **Réserver un usage réel au matériel et aux modèles européens.** Un seul, mesuré avec vos propres cas, publié même s'il déçoit.
3. **Écrire ses applications pour pouvoir changer d'étage.** Un logiciel qui ne fonctionne que sur une marque de puce a déjà choisi pour vous.
4. **Acheter à plusieurs.** Un relais mutualisé entre entreprises d'un même secteur coûte moins cher à chacune, et donne au fournisseur une raison d'exister.
5. **Payer la différence, et la nommer.** Un surcoût de souveraineté est une assurance. Il doit avoir un montant, un propriétaire et une date de revue, sans quoi il devient une subvention ou une excuse.

Ces gestes ne protègent pas que vous. Le chapitre 4 a décrit un risque qu'aucune entreprise ne voit depuis son bureau : tout le monde loue au même, et tombe, obéit ou se trompe en même temps. On ne le réduit pas seul, mais chacun peut cesser de l'aggraver. Des entreprises qui gardent leurs règles, leurs cas et leur mémoire ne se trompent pas toutes de la même façon. **La diversité des jugements est un bien commun, et elle se fabrique une maison à la fois.**

## Et si je me trompais ? {.unnumbered}
La pile complète peut ne jamais voir le jour. L'Europe a déjà annoncé des ambitions numériques qui se sont perdues en comités, et un appel d'offres dont les deux lots ont été reportés n'est pas une usine. Même achevée, elle dépendra de minerais, de machines et de talents venus d'ailleurs.

C'est pourquoi rien, dans ce livre, ne repose sur son succès. Vos règles, votre mémoire, votre jugement et vos équipes vous serviront sur n'importe quelle pile. Si l'Europe construit la sienne, vous serez prêt à l'employer. Si elle échoue, vous serez parmi ceux qui savent encore décider.

L'intelligence d'une entreprise s'écrit, s'exerce et se transmet. Celle d'un continent aussi.

---

### Notes {.unnumbered}
1. RTE, *Réussir l'électrification de la France*, 3 juillet 2026. Les 200 projets comprennent des centres de données, de l'hydrogène et de l'industrie lourde.
2. Commission européenne, communiqué IP/26/1708, 30 juillet 2026 ; EuroHPC, page de l'appel d'offres, consultée en décembre 2026. Les annonces de matériel portent notamment sur AMD, Nvidia et Qualcomm.
3. Epoch AI, fiche « Mistral Bruyères-le-Châtel », 27 novembre 2026 : environ 31 mégawatts de puissance informatique, processeurs Nvidia. Estimation par images satellite et sources publiques.
4. SiPearl et Axelera AI, communiqué du 3 décembre 2026. Annonce commerciale.
5. Jon Peddie Research, *Europe builds its own AI server*, 2026. Le lieu de fabrication de l'accélérateur d'Axelera n'y est pas précisé.
6. Commission européenne, proposition de *Cloud and AI Development Act*, COM(2026) 502, 3 juin 2026, en cours d'examen au Parlement européen.
7. Estimation de la Commission européenne, citée par Covington, 11 juin 2026.
8. *SiliconANGLE*, 17 décembre 2026. Les grandes entreprises doivent aussi signer un accord de licence : voir le chapitre 17.
9. Mistral AI, *Mistral Large 4*, rapport technique, 2026 : préentraînement sur 3 840 processeurs Nvidia GB200, dans un centre de données de Mistral près de Paris, que le rapport ne nomme pas. Poids publiés le 29 octobre 2026.
10. Eurostat, 18 mars 2026 : taux de dépendance énergétique de l'Union, toutes énergies confondues, en 2024.
11. Agence d'approvisionnement d'Euratom, observatoire du marché, données 2025 : Canada 36,7 %, Kazakhstan 20,3 %, Russie 16 %, aucune livraison d'origine européenne. Les stocks couvrent en moyenne plus de trois rechargements de réacteur.
12. Cour des comptes européenne, *Matières premières critiques pour la transition énergétique*, rapport spécial 04/2026, février 2026. La Cour juge peu fiables les données disponibles : ces ordres de grandeur sont donc à manier avec prudence.
