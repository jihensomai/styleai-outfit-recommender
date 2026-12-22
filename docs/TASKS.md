# Tâches de StyleAI

Une tâche = une session courte avec Claude Code = un commit. Cocher la case dans le même commit.
Les tâches marquées **(toi)** ne peuvent pas être faites par Claude Code.
Les étapes et leurs critères de fin viennent de `PLAN.md`.

## Étape 0 : préparer le dépôt

- [ ] 0.1 **(toi)** Créer le dépôt privé, avec README et licence
- [ ] 0.2 **(toi)** Ajouter le `.gitignore` avant toute photo
- [ ] 0.3 **(toi)** Ajouter `CLAUDE.md`, `docs/PLAN.md`, `docs/ARCHITECTURE.md`, `docs/TASKS.md` et les captures dans `docs/maquette/`
- [ ] 0.4 **(toi)** Relire `ARCHITECTURE.md` et noter ce qui n'est pas clair

## Étape 1 : tester la détection

- [ ] 1.1 **(toi)** Mettre 15 photos variées dans `data/photos/` : miroir, extérieur, veste ouverte, lumière faible
- [ ] 1.2 **(toi)** Compter à la main les vêtements visibles sur chaque photo, dans `data/verite.csv`
- [ ] 1.3 Créer l'environnement Python et vérifier que YOLOS se charge
- [ ] 1.4 Lancer la détection et garder seulement les vêtements et les chaussures
- [ ] 1.5 Afficher les cadres et enregistrer chaque pièce découpée
- [ ] 1.6 Comparer à `verite.csv` : pièces trouvées, manquées, inventées, selon le seuil de confiance
- [ ] 1.7 Créer `docs/RESULTATS.md` avec les chiffres et les cas d'échec
- [ ] 1.8 **(toi)** Décider : continuer, changer de modèle, ou donner plus de place aux basiques

**Fini quand** tu sais combien de pièces sont trouvées et lesquelles échouent.

## Étape 2 : garde-robe

- [ ] 2.1 Docker Compose avec PostgreSQL, FastAPI et React qui démarrent ensemble
- [ ] 2.2 Table `garments`, première migration, utilisateur par défaut
- [ ] 2.3 Routes pour lister, corriger et archiver un vêtement, avec tests
- [ ] 2.4 Ajout de basiques sans photo
- [ ] 2.5 Écran « Garde-robe » avec filtres et correction
- [ ] 2.6 Envoi de photos : vérification du fichier, retrait des données EXIF
- [ ] 2.7 Détection en tâche de fond, avec suivi de l'état
- [ ] 2.8 Couleur par K-Means, comparée à la couleur moyenne
- [ ] 2.9 Embeddings FashionSigLIP et repérage des doublons
- [ ] 2.10 Écran d'import : valider, corriger, ignorer
- [ ] 2.11 Suppression de la photo d'origine, même si l'analyse échoue
- [ ] 2.12 **(toi)** Enregistrer 15 de tes vêtements et noter ce que tu as dû corriger

**Fini quand** 15 de tes vêtements sont enregistrés et corrigés.

## Étape 3 : trois tenues avec des règles

- [ ] 3.1 Moteur en Python pur : construire les combinaisons, avec tests
- [ ] 3.2 `RuleScorer` : occasion, couleurs, contraste, avec un test par règle
- [ ] 3.3 Service météo Open-Meteo, gardé une heure, avec repli si l'API ne répond pas
- [ ] 3.4 Position ou ville enregistrée une seule fois
- [ ] 3.5 Règles de température et de pluie
- [ ] 3.6 Choix de trois tenues différentes et codes de raison
- [ ] 3.7 Route `POST /outfits/suggest`, tenues enregistrées
- [ ] 3.8 Écran « Je mets quoi aujourd'hui ? »
- [ ] 3.9 Changer une seule pièce
- [ ] 3.10 « Je la porte » et prise en compte des derniers jours
- [ ] 3.11 « J'aime » et « Je n'aime pas » enregistrés, pour servir à l'étape 6
- [ ] 3.12 **(toi)** L'utiliser cinq matins de suite et ajuster les règles

**Fini quand** tu l'utilises plusieurs matins de suite sans jamais saisir la météo.

## Étape 4 : « Je l'achète ? »

- [ ] 4.1 **(toi)** Annoter à la main une cinquantaine de paires : doublon ou non
- [ ] 4.2 Régler le seuil de doublon sur ces paires, noter précision et rappel
- [ ] 4.3 Calcul du verdict et du nombre de tenues par occasion, avec tests
- [ ] 4.4 Route `POST /purchases/check` et bouton « Je l'ai acheté »
- [ ] 4.5 Écran « Je l'achète ? »
- [ ] 4.6 **(toi)** Tester sur 10 vrais articles et dire si tu es d'accord avec chaque verdict

**Fini quand** les trois verdicts sortent sur de vrais articles.

## Étape 5 : modèle de compatibilité

- [ ] 5.1 Télécharger Polyvore Outfits hors de Git et vérifier les découpages
- [ ] 5.2 Mesurer `RuleScorer` sur Polyvore : c'est le score à battre
- [ ] 5.3 Calculer et enregistrer les embeddings une seule fois
- [ ] 5.4 Entraîner le petit réseau, suivre la validation
- [ ] 5.5 Mesure finale sur le test : AUC et pièce manquante
- [ ] 5.6 **(toi)** Noter 100 tenues de ta garde-robe, avec quelques proches
- [ ] 5.7 Comparer règles et modèle sur ces 100 tenues
- [ ] 5.8 Brancher `CompatibilityScorer` seulement s'il fait mieux
- [ ] 5.9 Comparer EfficientNet, FashionSigLIP et YOLOS pour la catégorie

**Fini quand** le tableau de résultats est écrit, même si le modèle perd.

## Étape 6 : tes goûts

- [ ] 6.1 **(toi)** Donner au moins 50 réactions
- [ ] 6.2 Régression logistique sur les réactions
- [ ] 6.3 Comparer à la note de compatibilité seule, en testant sur les réactions les plus récentes
- [ ] 6.4 Écran « Mon style » : couleurs, styles, pièces oubliées
- [ ] 6.5 Courbe de la part de tenues aimées par semaine

**Fini quand** la comparaison est écrite, avec ses limites.

## Étape 7 : mise en ligne

- [ ] 7.1 Garde-robe d'exemple sans photo personnelle
- [ ] 7.2 Mesurer la mémoire utilisée et choisir l'hébergeur
- [ ] 7.3 Déployer la démo
- [ ] 7.4 Tests lancés automatiquement par GitHub Actions
- [ ] 7.5 README : captures, lien, schéma, tableau de résultats, limites
- [ ] 7.6 **(toi)** Enregistrer une courte vidéo
- [ ] 7.7 **(toi)** Vérifier qu'aucune photo ni mot de passe n'est dans l'historique Git, puis rendre le dépôt public
- [ ] 7.8 **(toi)** Faire essayer le site à quelqu'un sans l'aider

**Fini quand** quelqu'un d'autre s'en sert sans ton aide.
