# Périmètre et suite

Ce que le projet couvre, comment lire ses résultats, et ce qui vient ensuite.

## Ce que le projet couvre

- **Trois départements**, Nord, Rhône et Loire-Atlantique, et les ventes de 2022 à 2025.
- **Les ventes reliées à un DPE**, soit 20,7 % à 22,2 % selon le département. Elles
  peuvent être différentes des autres ventes.
- **Un choix de communes à étudier.** L'écart de prix ne dit pas combien une
  rénovation rapporterait ([explication](07_analyse.md)).

## Comment lire les résultats

| Sujet | À savoir |
|---|---|
| Fourchettes | Elles mesurent le hasard de l'échantillon, pas les erreurs de liaison. Avec 134 fourchettes à 95 %, 6 ou 7 peuvent se tromper par simple hasard. |
| Liaison vente ↔ DPE | Le contrôle est au-dessus de 86 % dans le Nord et la Loire-Atlantique, et juste au seuil de 80,0 % dans le Rhône. |
| Appartements | Deux appartements du même immeuble ont le même numéro de rue : ce contrôle ne dit pas si c'est le bon logement. |
| Plusieurs DPE possibles | Le DPE dont la surface est la plus proche est gardé. |
| Lyon | Chaque arrondissement est traité comme une commune. Sur la carte, il faut zoomer pour séparer les 9 points. 61 DPE portent le code 69123, sans arrondissement : ils ne sont pas reliés. |
| Codes de commune | 3 codes DVF (69152, 69159, 59070) ne sont pas dans la liste actuelle. Ce sont probablement des communes fusionnées, ce qui n'est pas vérifié. |
| Tests | Le mini jeu couvre les cas prévus, et les tests dbt contrôlent les vraies données. Pour la fourchette, le test vérifie que l'écart est à l'intérieur, pas une valeur exacte. |
| Internet | La carte de fond et GitHub Actions ont besoin d'une connexion. |

## La suite

1. Comparer des logements de même époque et de même taille.
2. Suivre des logements avant et après travaux.
