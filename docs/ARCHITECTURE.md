# Architecture de StyleAI

Ce document fixe les choix techniques. `PLAN.md` dit quoi construire et dans quel ordre. En cas de désaccord entre les deux, demander avant de coder.

## 1. Principes

1. **Un seul moteur de tenues** sert les deux parcours, « Je mets quoi aujourd'hui ? » et « Je l'achète ? ».
2. **Le moteur ne connaît ni la base ni le web.** Il reçoit des objets Python et renvoie des tenues notées. On peut donc le tester sans rien démarrer.
3. **La note est interchangeable.** On commence avec des règles. Le modèle entraîné prend leur place sans changer l'API ni les écrans.
4. **L'utilisateur a le dernier mot.** Toute détection se corrige, et une correction n'est jamais écrasée par un modèle.
5. **Les photos d'origine ne sont pas conservées.** On garde seulement l'image de chaque vêtement.

## 2. Technologies

| Partie | Choix | Pourquoi |
| --- | --- | --- |
| Site | React, TypeScript, Vite | Standard et rapide à démarrer |
| Serveur | Python 3.12, FastAPI, Pydantic | Même langage que le ML |
| Base | PostgreSQL, SQLAlchemy, Alembic | Données reliées entre elles, migrations suivies |
| ML | PyTorch, Transformers, OpenCLIP, scikit-learn | Chargent directement les modèles choisis |
| Tests | pytest, Vitest | |
| Lancement | Docker Compose | Une commande pour tout démarrer |

Pas de base vectorielle ni de file de tâches (Celery, Redis) au départ : une garde-robe compte au plus quelques centaines de pièces, NumPy suffit.

## 3. Organisation des dossiers

```
styleai/
├── CLAUDE.md
├── docs/
│   ├── PLAN.md
│   ├── ARCHITECTURE.md
│   ├── RESULTATS.md          mesures de chaque modèle
│   └── maquette/             captures d'écran
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/              routes, sans logique métier
│   │   ├── db/               modèles SQLAlchemy, session
│   │   ├── schemas/          entrées et sorties Pydantic
│   │   ├── services/         import, météo, garde-robe, achat
│   │   ├── engine/           moteur de tenues, Python pur
│   │   └── vision/           détection, catégorie, couleur, embedding
│   ├── migrations/
│   └── tests/
├── frontend/
│   └── src/
│       ├── pages/            Today, Buy, Closet, Import, Style
│       ├── components/
│       └── api/              appels au serveur
└── ml/
    ├── notebooks/            essais, dont l'étape 1
    ├── training/             scripts d'entraînement
    └── evaluation/           scripts de mesure
```

`data/`, les poids des modèles et `.env` restent hors de Git.

## 4. Base de données

Chaque table a un `id` (UUID) et un `created_at`. Toutes les tables personnelles portent un `user_id`, même tant qu'il n'y a qu'un seul utilisateur, pour ne pas refaire la base à la mise en ligne.

**users** : `city`, `latitude`, `longitude`, `timezone`

**garments** : un vêtement
| Champ | Type | Note |
| --- | --- | --- |
| `category` | enum | `top`, `bottom`, `dress`, `outerwear`, `shoes` |
| `type` | texte | chemise, jean, bottines… |
| `color` | enum | nom de la palette, voir section 6 |
| `color_hex` | texte | couleur mesurée |
| `formality` | décimal, 0 à 3 | 0 sport, 3 habillé |
| `warmth` | entier, 0 à 3 | |
| `waterproof` | booléen | |
| `style` | texte | casual, classique, minimaliste… |
| `image_path` | texte, facultatif | vide pour un basique ajouté sans photo |
| `embedding` | tableau de réels, facultatif | |
| `embedding_model` | texte, facultatif | pour savoir quand recalculer |
| `source` | enum | `photo`, `basic`, `purchase` |
| `corrected_fields` | tableau de textes | champs corrigés à la main, à ne jamais écraser |
| `archived_at` | date, facultatif | un vêtement retiré est archivé, pas supprimé |

**import_jobs** : `status` (`pending`, `running`, `done`, `failed`), `photo_count`, `error`

**detections** : une pièce trouvée, en attente de validation
`job_id`, `image_path`, `category`, `type`, `color`, `confidence`, `embedding`, `duplicate_of` (vêtement ou détection), `status` (`pending`, `accepted`, `ignored`)

**outfits** : une tenue proposée
`date`, `occasion`, `score`, `scorer` (nom et version de la note), `reasons` (JSON), `weather` (JSON)

**outfit_items** : `outfit_id`, `garment_id`, `slot`

**feedback** : `outfit_id`, `value` (`like`, `dislike`, `swap`), `slot` (pour un changement de pièce)

**purchase_checks** : un article testé dans « Je l'achète ? »
`image_path`, `category`, `type`, `color`, `embedding`, `verdict` (`yes`, `no`, `unsure`), `outfit_count`, `duplicate_of`, `garment_id` (rempli s'il est acheté)

**wears** : `garment_id`, `outfit_id`, `date`. Sert à éviter les répétitions et à trouver les pièces oubliées.

Garder `scorer` et `weather` avec chaque tenue est indispensable : ce sont eux qui permettront de comparer les règles et le modèle.

## 5. API

Toutes les routes commencent par `/api`.

| Méthode et route | Rôle |
| --- | --- |
| `POST /imports` | Envoie 1 à 15 photos, renvoie un `job_id` |
| `GET /imports/{id}` | État de l'import et pièces trouvées |
| `POST /imports/{id}/confirm` | Valide, corrige ou ignore les pièces |
| `GET /garments` | Garde-robe, filtre par catégorie |
| `POST /garments/basics` | Ajoute des basiques sans photo |
| `PATCH /garments/{id}` | Corrige une pièce |
| `DELETE /garments/{id}` | Archive une pièce |
| `GET /weather/today` | Météo du jour pour la position enregistrée |
| `PUT /me/location` | Enregistre la position ou la ville |
| `POST /outfits/suggest` | `{occasion, exclude_ids}` : renvoie trois tenues |
| `POST /outfits/{id}/swap` | `{slot}` : change une seule pièce |
| `POST /outfits/{id}/feedback` | `like` ou `dislike` |
| `POST /outfits/{id}/wear` | « Je la porte » |
| `POST /purchases/check` | Photo d'un article : renvoie le verdict |
| `POST /purchases/{id}/add` | « Je l'ai acheté » |
| `GET /style` | Couleurs, styles, pièces oubliées |

Exemple de réponse de `POST /outfits/suggest` :

```json
{
  "weather": {"feels_like": 15, "rain": false, "stale": false},
  "outfits": [
    {
      "id": "…",
      "score": 78,
      "items": [{"slot": "top", "garment_id": "…"}],
      "reasons": [
        {"code": "single_accent", "garment_id": "…"},
        {"code": "forgotten_item", "garment_id": "…", "days": 48}
      ]
    }
  ]
}
```

Le serveur renvoie des codes de raison, et le site écrit les phrases. Les textes restent ainsi à un seul endroit.

## 6. Moteur de tenues

```python
class Scorer(Protocol):
    name: str
    def score(self, outfit: Outfit, context: Context) -> ScoredOutfit: ...
```

`Context` contient l'occasion, la météo, l'historique et les goûts. Trois implémentations, dans cet ordre : `RuleScorer` (étape 3), `CompatibilityScorer` (étape 5), `PersonalScorer` (étape 6).

**Étapes d'une suggestion**
1. Construire les combinaisons : haut, bas et chaussures, ou robe et chaussures, avec ou sans veste.
2. Écarter celles que la météo interdit.
3. Noter les autres.
4. Choisir trois tenues en pénalisant les pièces déjà utilisées dans les deux autres.

Au-delà de 20 000 combinaisons, garder les 15 meilleures pièces de chaque catégorie avant de combiner.

**Règles de départ**, reprises de la maquette. Ce sont des valeurs à ajuster, pas des vérités :

| Occasion | Niveau habillé visé |
| --- | --- |
| Université | 1,1 |
| Sortie | 1,4 |
| Travail | 2,1 |
| Soirée | 2,3 |

- Pénalité quand les pièces s'éloignent du niveau visé, ou sont trop différentes entre elles.
- Bonus pour une seule couleur forte, pénalité à partir de deux.
- Pénalité si le haut et le bas ont presque la même clarté.
- Pénalité si la tenue est trop chaude ou trop légère pour la température ressentie.
- Bonus aux pièces imperméables s'il pleut.
- Pénalité pour une pièce portée hier, léger bonus après 20 jours sans la porter.

**Palette :** blanc, écru, gris, anthracite, noir, brut, bleu clair, marine, beige, camel, marron, kaki (neutres) ; bleu ciel, vert sapin, bordeaux, rouge vif (fortes). À compléter avec les couleurs de ta vraie garde-robe.

**Verdict d'achat**
1. Si une pièce de même catégorie est très proche, la réponse est « Non, tu l'as presque déjà ».
2. Sinon, compter les combinaisons réussies avec l'article. À partir de 50 %, la réponse est « Oui ».
3. En dessous, « Pas sûr ».

La météo et l'historique ne comptent pas dans ce calcul. Le seuil de similarité se règle à l'étape 4 sur des paires annotées à la main.

## 7. Import de photos

```
photo → YOLOS → tri des classes → découpe → catégorie, couleur, embedding → doublons → validation → photo supprimée
```

- **Détection :** `valentinafeve/yolos-fashionpedia`. Le modèle repère aussi des détails (col, manche, poche) : ne garder que les vêtements et les chaussures. Il renvoie des cadres, pas des contours.
- **Catégorie :** d'abord la classe donnée par YOLOS, puis comparaison avec FashionSigLIP et EfficientNet à l'étape 5.
- **Couleur :** K-Means sur le centre du cadre, car les bords contiennent du fond et de la peau.
- **Embedding :** `Marqo/marqo-fashionSigLIP`, chargé avec OpenCLIP. Lire la dimension au chargement au lieu de l'écrire en dur.
- **Doublons :** similarité cosinus, avec les pièces déjà enregistrées et entre les photos du même import.
- **Exécution :** tâche de fond FastAPI, et le site interroge `GET /imports/{id}`. Les modèles se chargent une seule fois.

Une détection sous le seuil de confiance est montrée « à vérifier », jamais ajoutée en silence.

## 8. Météo

- Source : `https://api.open-meteo.com/v1/forecast`, sans clé pour un usage non commercial.
- Paramètres : `latitude`, `longitude`, `hourly=apparent_temperature,precipitation_probability,wind_speed_10m`, `forecast_days=1`, `timezone=auto`.
- L'appel part du serveur, jamais du navigateur, et le résultat est gardé une heure par position.
- Résumé : température ressentie entre 8 h et 20 h, pluie si la probabilité atteint 50 % sur ces heures (seuil à ajuster).
- Si l'utilisateur refuse la géolocalisation, il saisit sa ville, convertie en coordonnées par l'API de géocodage d'Open-Meteo.
- Si l'API ne répond pas, renvoyer la dernière météo connue avec `stale: true`.
- Citer Open-Meteo dans le pied de page (licence CC BY 4.0).

## 9. Sécurité et vie privée

- Accepter seulement JPEG, PNG et WebP, 10 Mo maximum, et vérifier le contenu réel du fichier.
- Retirer les métadonnées EXIF, qui peuvent contenir la position.
- Supprimer la photo d'origine dès la fin de l'analyse, même en cas d'échec.
- Arrondir la position à deux décimales avant de l'enregistrer.
- Aucune image Polyvore dans la démo publique ni dans le dépôt : leurs droits ne sont pas clairs.

## 10. Mise en ligne

Les modèles de vision demandent beaucoup de mémoire et peuvent dépasser une offre gratuite. La démo publique démarre donc avec une garde-robe déjà analysée. L'import peut rester local et être montré en vidéo. À trancher à l'étape 7.

## 11. Décisions encore ouvertes

- Connexion des utilisateurs : aucune avant l'étape 7.
- Hébergeur : à choisir à l'étape 7, selon la mémoire mesurée.
- Catégorie finale : YOLOS, FashionSigLIP ou EfficientNet, selon les mesures.
