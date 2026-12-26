## 1. Profils de référence

L'équilibrage est conçu pour **3 personnages**.

| Profil    | Niveau de départ | Bonus permanent d'XP |
| --------- | ---------------- | -------------------- |
| Minimal   | 1                | +0                   |
| Référence | 3                | +3                   |

Le profil de référence représente une équipe ayant investi dans ses améliorations permanentes, sans disposer nécessairement de toutes les améliorations possibles.

Les règles d'XP sont détaillées dans [[Progression des personnages]].

## 2. Simulation de progression

Estimation fondée sur une moyenne de 5,93 combats ordinaires par étage, plus le boss. Les trois difficultés ordinaires sont supposées équiprobables.

|Étage|XP gagnée (profil minimal)|Niveau atteint|XP gagnée (profil de référence)|Niveau atteint|
|---|---|---|---|---|
|1|16,9|3|22,8|4|
|2|23,8|4|34,7|5|
|3|30,7|5|43,6|7|
|4|37,7|7|54,5|8|
|5|44,6|8|63,4|10|
|6|51,5|9|72,3|11|
|7|58,5|10|79,3|12|
|8|65,4|11|86,2|14|
|9|72,3|13|93,1|15|
|10|79,3|14|100,1|16|

Les niveaux indiqués correspondent au niveau atteint en fin d'étage, après application des seuils successifs et conservation de l'XP excédentaire.

Ces résultats sont des estimations moyennes : ils ne garantissent pas le niveau effectivement atteint au cours d'une run.

## 3. Niveaux de référence par étage

Les niveaux suivants servent de base à la conception des rencontres. Ils restent provisoires jusqu'aux tests en jeu.

|Étage|Niveau de référence|
|---|---|
|1|3|
|2|5|
|3|6|
|4|8|
|5|9|
|6|11|
|7|12|
|8|13|
|9|15|
|10|16|

## 4. Budget d'XP des rencontres

Le budget correspond à la somme des XP des monstres de la rencontre. Il est calculé pour trois personnages, à partir des seuils de rencontre de D&D 5e 2024.

Pour INFERNITY, les correspondances proposées sont :

- **Facile :** seuil _Moderate_ de D&D 2024.
- **Moyen :** seuil _High_ de D&D 2024.
- **Difficile :** 120 % du seuil _High_ de D&D 2024.

Le palier difficile est une adaptation spécifique à INFERNITY afin de conserver des rencontres dangereuses.

|Étage|Niveau de référence|Combat facile|Combat moyen|Combat difficile|
|---|---|---|---|---|
|1|3|675 XP|1 200 XP|1 440 XP|
|2|5|2 250 XP|3 300 XP|3 960 XP|
|3|6|3 000 XP|4 200 XP|5 040 XP|
|4|8|5 100 XP|6 300 XP|7 560 XP|
|5|9|6 000 XP|7 800 XP|9 360 XP|
|6|11|8 700 XP|12 300 XP|14 760 XP|
|7|12|11 100 XP|14 100 XP|16 920 XP|
|8|13|12 600 XP|16 200 XP|19 440 XP|
|9|15|16 200 XP|23 400 XP|28 080 XP|
|10|16|18 300 XP|29 400 XP|35 280 XP|

Ces budgets sont des valeurs de départ, pas une garantie de difficulté. La composition des monstres, leurs capacités et leurs interactions doivent également être examinées.

## 5. Conclusion

Le budget théorique est déterminé par l'étage et la difficulté de la rencontre. Les rencontres sont ensuite conçues manuellement et enregistrées dans [[Catalogue des combats]].

Les budgets proposés doivent être testés avec le profil de référence et comparés aux résultats réels. Ils pourront être ajustés si les combats sont trop faciles, trop punitifs ou trop dépendants de la composition des monstres.

Les combats de boss sont traités séparément dans [[Équilibrage des boss]].

## 6. Nombre d'ennemis aux étages 1 et 2

Aux étages 1 et 2, les personnages disposent de peu d'effets de zone :
à budget d'XP égal, une salle peuplée de nombreux ennemis faibles est
plus dure que sa difficulté affichée (économie d'actions défavorable,
attaques concentrées sur un personnage), et une créature seule est plus
facile et plus aléatoire (un contrôle qui passe peut clore le combat).

Règle de conception pour les compositions des étages 1 et 2 :

- **Facile :** 2 à 5 ennemis.
- **Moyen :** 3 à 5 ennemis.
- **Difficile :** 2 à 3 ennemis, dont une ou deux élites.
- Jamais 7 ennemis ou plus, et jamais de créature seule hors boss :
  une élite reçoit une petite escorte plutôt qu'un budget en solo.

La difficulté affichée reste la référence pour l'XP et les probabilités
de butin : on ajuste les compositions pour qu'elle soit fiable, on ne
reclasse pas les salles après coup.

## 7. Nombre de joueurs et renforts

Le catalogue des combats est calibré pour **3 joueurs, qui est le
minimum**. Au-delà, on ne réduit ni ne réécrit les compositions : chaque
salle de combat reçoit des **renforts** à la génération du parcours.

- **3 joueurs :** composition du catalogue telle quelle.
- **4 joueurs :** composition + 1 renfort.
- **5 joueurs :** composition + 2 renforts.

Le renfort est défini par étage et par difficulté dans les données de la
plateforme (`COMBAT_REINFORCEMENTS`, source unique) et vaut environ 30 %
du budget d'XP de la salle, de sorte que le budget total suit le facteur
× 1,3 à 4 joueurs et × 1,6 à 5 joueurs. La composition générée affiche
directement le renfort et le total d'XP : rien n'est à adapter à la
table.

Le boss ne reçoit pas de renforts : ses points de vie sont multipliés par
1,3 à 4 joueurs et par 1,6 à 5 joueurs.

L'expérience gagnée, les probabilités de butin, les pièces infernales et
les probabilités de modificateurs de salles ne dépendent pas du nombre de
joueurs : la progression collective reste identique quelle que soit la
taille du groupe.

## 8. Taille du catalogue et tirage sans remise

Chaque case du catalogue (étage × difficulté) contient **8 compositions**.
À la génération d'un étage, les compositions sont tirées **sans remise**
par difficulté : les 8 compositions d'une case sont épuisées avant qu'une
composition puisse réapparaître sur la même carte.

Règles de conception des compositions, tous étages :

- Budget d'XP à ±15 % de la cible du tableau de la section 4.
- Pas de créature seule sans actions légendaires ; une élite reçoit une
  escorte plutôt qu'un budget en solo.
- Maximum 10 ennemis par composition, sauf thème de horde assumé.
- Varier les mécaniques : lanceurs de sorts, volants, contrôle, types de
  dégâts élémentaires, familles de monstres.
