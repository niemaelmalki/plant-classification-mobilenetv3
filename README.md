# Classification de 3 plantes avec MobileNetV3

Modèle de reconnaissance d'images pour trois classes :

- `Salvia_officinalis` (sauge officinale)
- `Salvia_rosmarinus` (romarin)
- `Urtica_dioica` (grande ortie)

## Données

2 650 images, réparties à environ 80 % / 20 % :

| Ensemble | Images | Rôle |
|---|---|---|
| `train` | 2 119 | Entraînement |
| `val` | 531 | Validation et test |

```
AI_Projet_224/
├── train/
│   ├── Salvia_officinalis/
│   ├── Salvia_rosmarinus/
│   └── Urtica_dioica/
└── val/
    ├── Salvia_officinalis/
    ├── Salvia_rosmarinus/
    └── Urtica_dioica/
```

## Préparation (sur PC)

```powershell
py -m pip install pillow pillow-heif imagehash tqdm
```

1. `py doublons.py` : détecte les doublons exacts (SHA-256) et visuels (pHash). Mettre `DRY_RUN = False` pour les déplacer.
2. `py split.py` : convertit en JPG et répartit dans `train` et `val` (dossier `AI_Projet`).
3. `py redim.py` : corrige l'orientation et recadre en 224×224 (dossier `AI_Projet_224`).

Les chemins sont définis au début de chaque script et doivent être adaptés à votre machine.

## Entraînement (Google Colab)

1. Compresser `AI_Projet_224` en `.zip` et l'envoyer dans Google Drive.
2. Dans Colab, activer le GPU : **Exécution > Modifier le type d'exécution > GPU T4**.
3. Exécuter les cellules dans l'ordre : chargement des données, entraînement, test, prédiction.

| Paramètre | Valeur |
|---|---|
| Modèle | MobileNetV3 Small, pré-entraîné sur ImageNet |
| Méthode | Transfer learning (seul le classifieur est entraîné) |
| Taille des lots | 32 |
| Optimiseur | Adam, taux d'apprentissage 0,001 |
| Fonction de perte | Cross-entropy |
| Époques | 10 |

Le meilleur modèle est enregistré dans `plantes.pt`.

## Résultats

La précision sur `val` atteint **100 %** à partir de la 3e époque.

## Limites

- `val` sert à la fois à choisir le modèle et à le tester.
- Des photos très proches, issues d'une même séance, peuvent se trouver dans `train` et dans `val`. Le score peut donc surestimer les performances réelles.
- Le modèle ne connaît que ces 3 plantes : toute autre image sera classée dans l'une d'elles.

## Améliorations possibles

- Tester avec de nouvelles photos (autres jours, fonds et éclairages).
- Ajouter une classe « autre ».
