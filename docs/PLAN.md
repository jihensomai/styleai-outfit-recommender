# Plan du projet StyleAI

22 décembre 2026

StyleAI répond à deux questions avec les vêtements que tu possèdes déjà : « Je mets quoi aujourd’hui ? » et « Je l’achète ? ». Les deux reposent sur le même moteur, une note de compatibilité entre vêtements, donc le second parcours coûte peu une fois le premier construit.

## Les deux parcours

**Je mets quoi aujourd’hui ?** Tu choisis une occasion, l’outil lit la météo de ta ville via une API, et tu reçois trois tenues complètes composées avec tes vêtements. Chaque tenue est expliquée. Tu peux l’aimer, la refuser, ou changer une seule pièce, et les suggestions suivantes en tiennent compte.

**La météo est automatique.** Tu n’as rien à saisir : le site demande ta position une seule fois, ou ta ville si tu refuses. Le serveur appelle ensuite [Open-Meteo](https://open-meteo.com/en/docs) et récupère, heure par heure, la température ressentie, le risque de pluie et le vent. Le moteur en déduit s’il faut une veste, des chaussures pour la pluie ou des matières légères. Le résultat est gardé une heure pour limiter les appels. Si l’API ne répond pas, l’outil utilise la dernière météo connue et le signale.

**Je l’achète ?** Tu ajoutes la photo d’un article. L’outil compte les tenues qu’il crée avec ta garde-robe, te dit s’il fait doublon, et montre trois façons de le porter.

**Remplir la garde-robe sans tout photographier.** C’est la condition pour que l’outil serve à quelqu’un. Trois entrées, de la plus rapide à la plus précise :

- importer 10 à 15 photos où l’on te voit en entier, l’outil repère les vêtements et regroupe les doublons ;
- toucher tes basiques dans une liste, sans photo ;
- photographier plusieurs pièces posées ensemble.

Hors du projet : vente en ligne, essayage virtuel, réseau social et application mobile native.

## L’architecture

```
Photos et basiques → Détection → Description → Garde-robe
Garde-robe + occasion et météo + goûts et historique → Moteur de tenues
Moteur de tenues → « Je mets quoi aujourd’hui ? » et « Je l’achète ? »
```

Le moteur commence avec des règles simples, puis le modèle entraîné prend leur place sans toucher aux écrans. Le détail est dans `ARCHITECTURE.md`.

## Le machine learning

Chaque brique est comparée à une solution simple. C’est cette comparaison qui donne de la valeur au projet sur un CV : elle montre ce que le modèle apporte vraiment.

| Brique | Modèle | Comparé à | Mesure |
| --- | --- | --- | --- |
| Repérer les vêtements sur une photo | YOLOS entraîné sur Fashionpedia, déjà prêt | Photo entière, sans détection | Part des pièces trouvées sur tes propres photos |
| Reconnaître la catégorie | EfficientNet en transfer learning | FashionSigLIP sans entraînement | F1 par catégorie |
| Trouver la couleur | K-Means sur les pixels du vêtement découpé | Couleur moyenne | Part de couleurs que tu n’as pas à corriger |
| Repérer les doublons | Embeddings FashionSigLIP et similarité cosinus | Même catégorie et même couleur | Précision et rappel sur des paires annotées à la main |
| Noter une tenue | Petit réseau sur les embeddings, entraîné sur Polyvore Outfits | Règles de couleurs et de style | AUC et « pièce manquante » |
| Apprendre tes goûts | Régression logistique sur tes « j’aime » et « je n’aime pas » | Note de compatibilité seule | Part de tenues aimées, semaine après semaine |

Pour la note de tenue, le repère est l’article qui a introduit Polyvore Outfits : [AUC de 0,86 et 56,2 % de bonnes réponses](https://arxiv.org/html/1803.09196) au test de la pièce manquante, où le hasard donne 25 %.

Le verdict d’achat ne demande aucun modèle de plus. Il réutilise la note de tenue et la détection des doublons.

## Données et modèles

Tout ce qu’il faut est disponible gratuitement, avec une réserve sur les droits des images Polyvore.

| Ressource | Sert à | Taille | Conditions |
| --- | --- | --- | --- |
| [Polyvore Outfits](https://www.github.com/mvasil/fashion-compatibility) | Entraîner la note de tenue | 68 306 tenues, 365 054 pièces, environ 6 Go | Code sous BSD-3. Droits des images à vérifier : une [copie dérivée](https://huggingface.co/datasets/owj0421/polyvore/blob/main/README.md) les classe « other » |
| [YOLOS Fashionpedia](https://huggingface.co/valentinafeve/yolos-fashionpedia) | Repérer les vêtements | 46 catégories | MIT. Aucune performance publiée, donc à mesurer |
| [Marqo-FashionSigLIP](https://huggingface.co/Marqo/marqo-fashionSigLIP) | Embeddings, doublons, catégorie | 0,2 milliard de paramètres | Apache 2.0 |
| [Open-Meteo](https://open-meteo.com/en/terms) | Météo du jour | Moins de 10 000 appels par jour | Sans clé, usage non commercial, source à citer (CC BY 4.0) |

Je retiens FashionSigLIP plutôt que FashionCLIP : sa fiche annonce une précision au premier résultat de 0,758 contre 0,681 pour retrouver des produits par catégorie. Ces chiffres viennent de l’éditeur du modèle.

Pour la démo en ligne, n’affiche pas d’images Polyvore. Utilise tes propres photos.

## Les étapes

L’ordre donne une démo utilisable dès l’étape 3, avant tout entraînement de modèle. On passe à la suite quand le critère de fin est atteint.

1. **Tester la détection sur tes photos.** Lancer YOLOS sur 15 de tes photos, dans un notebook. Fini quand tu sais combien de pièces sont trouvées et lesquelles échouent. À faire en premier, car tout l’import en dépend.
2. **Garde-robe.** API FastAPI, base PostgreSQL, import de photos, correction de la catégorie et de la couleur, liste de basiques. Fini quand 15 de tes vêtements sont enregistrés et corrigés.
3. **Trois tenues avec des règles.** Occasion, météo lue automatiquement sur Open-Meteo, couleurs, explications, changement d’une pièce. Fini quand tu l’utilises plusieurs matins de suite sans jamais saisir la météo. C’est la première version montrable.
4. **Je l’achète ?** Nombre de tenues créées, doublon, trois exemples. Fini quand les trois verdicts (oui, non, pas sûr) sortent sur de vrais articles.
5. **Modèle de compatibilité.** Entraînement sur Polyvore Outfits, comparaison avec les règles de l’étape 3, remplacement seulement s’il fait mieux. Fini quand le tableau de résultats est écrit.
6. **Tes goûts.** Réactions enregistrées, modèle personnel, courbe des tenues aimées. Fini avec au moins 50 réactions, un seuil que je propose et que tu peux ajuster.
7. **Mise en ligne.** Docker, démo publique avec une garde-robe d’exemple, README avec les résultats et une courte vidéo. Fini quand quelqu’un d’autre s’en sert sans ton aide.

Si le temps manque, arrête-toi après l’étape 5 et fais l’étape 7 : tu gardes les deux parcours et une vraie comparaison de modèles.

## Risques et questions ouvertes

- **La détection rate des vêtements sur de vraies photos** (selfie dans un miroir, veste qui cache le haut). Parade : correction en un clic et liste de basiques, déjà dans la maquette.
- **Polyvore ne ressemble pas à ta garde-robe.** Ce sont des images de produits sur fond uni. Parade : faire noter 100 tenues de ta garde-robe par toi et quelques proches, puis tester le modèle dessus.
- **Tu seras presque la seule personne à donner des réactions.** La courbe des goûts prouvera donc peu. Présente-la comme un essai personnel.
- **Les photos montrent des personnes.** Garde le vêtement découpé et supprime la photo d’origine après l’import.

À préciser de ton côté :

- [ ] Ton niveau en Python et en machine learning
- [ ] La date à laquelle le projet doit figurer sur ton CV
- [ ] L’accès à un GPU (Colab ou Kaggle conviennent pour l’étape 5, à confirmer)

## Sources

- [Learning Type-Aware Embeddings for Fashion Compatibility](https://arxiv.org/html/1803.09196) : taille de Polyvore Outfits et résultats de référence
- [Code et données Polyvore Outfits](https://www.github.com/mvasil/fashion-compatibility) : téléchargement et licence
- [Fiche YOLOS Fashionpedia](https://huggingface.co/valentinafeve/yolos-fashionpedia) : catégories et licence
- [Fiche Marqo-FashionSigLIP](https://huggingface.co/Marqo/marqo-fashionSigLIP) : licence et comparaison avec FashionCLIP
- [Conditions Open-Meteo](https://open-meteo.com/en/terms) : limites de l’accès gratuit
