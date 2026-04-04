# Rapprochement Bancaire Automatisé — Python

**Automatisation du rapprochement Grand Livre (compte 512) vs Relevé Bancaire**

---

## Contexte métier

En comptabilité d'assurance, le rapprochement bancaire consiste à comparer
le grand livre comptable (compte 512 — compte banque) avec le relevé bancaire
pour identifier les écarts et les suspens. Réalisé manuellement sur 500 à 2 000
lignes, ce travail prend 2 à 3 jours par mois. Ce script l'automatise en quelques secondes.

---

## Résultats sur le jeu de données ASSURVIA (Janvier 2025)

| Catégorie | Lignes | Montant |
|---|---|---|
| Rapprochées | 10 | 20 275,50 € |
| Suspens GL | 4 | 2 230,00 € |
| Suspens RB | 4 | 330,80 € |
| Écarts potentiels | 1 | 30,00 € |

---

## Fonctionnement

### Logique comptable appliquée

Le script implémente la convention comptable réelle :
un encaissement de prime est au **Débit** du compte 512 (GL) et au **Crédit**
du relevé bancaire. Le script gère cette inversion automatiquement via
une transformation algébrique des montants avant fusion.

### Étapes du script

1. **Chargement** des deux fichiers Excel avec gestion du header fusionné
2. **Nettoyage** — suppression ligne TOTAL, conversion dates, normalisation du sens (débit/crédit)
3. **Rapprochement exact** — fusion outer sur montant avec inversion des sens
4. **Détection des écarts** — comparaison cross-join sur les suspens restants (seuil paramétrable)
5. **Export Excel** — 5 onglets : SYNTHESE, Rapprochees, Suspens GL, Suspens RB, Ecarts potentiels

---

## Technologies

| Bibliothèque | Rôle |
|---|---|
| pandas | Chargement, nettoyage, fusion des DataFrames |
| openpyxl | Génération et mise en forme du fichier Excel de sortie |
| pathlib | Gestion des chemins indépendante de l'OS |

---

## Installation

```bash
git clone https://github.com/FredericMoussavou/01--rapprochement-bancaire-python.git
cd 01--rapprochement-bancaire-python
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
pip install -r requirements.txt
```

---

## Utilisation

Placez vos fichiers dans le dossier `data/` :
- `grand_livre_512_assurvia.xlsx` — Grand livre filtré sur le compte 512
- `releve_bancaire_assurvia.xlsx` — Relevé bancaire

```bash
python main.py
```

Le fichier de résultat est généré dans `output/export-final.xlsx`.

### Paramètre ajustable

```python
SEUIL_ECART = 50.0  # Seuil en euros pour la détection des écarts potentiels
```

---

## Structure du projet

```
rapprochement-bancaire/
│
├── data/
│   ├── grand_livre_512_assurvia.xlsx
│   ├── releve_bancaire_assurvia.xlsx
│   └── cas_de_test.txt          # Référentiel de validation
├── output/                      # Fichiers générés (non versionnés)
├── main.py                      # Script principal
├── requirements.txt
└── README.md
```

---

## Concepts comptables implémentés

- **Convention bancaire vs convention comptable** — inversion débit/crédit entre GL et relevé
- **Principe de séparation des sources** — deux fichiers indépendants garantissent l'objectivité
- **Principe d'exhaustivité** — chaque ligne est traitée, aucune ignorée
- **Principe de matérialité** — seuil paramétrable pour prioriser les écarts significatifs
- **Principe de clôture** — chaque ligne a un statut final : rapprochée, suspens ou écart

---

## Limites connues

- La fusion sur le montant seul peut créer de fausses paires si deux opérations
  ont exactement le même montant — en production, ajouter une clé date ou libellé (plus sûr car les
  dates en comptabilité sont rarement égales aux dates de valeur en banque)
- Le seuil d'écart (SEUIL_ECART = 50€) est à calibrer selon le contexte métier

---

## Compétences démontrées

- Manipulation avancée de DataFrames pandas (merge outer, cross join, filtrage booléen)
- Application de la logique comptable débit/crédit dans du code Python
- Génération de rapports Excel multi-onglets avec openpyxl
- Gestion de fichiers avec headers fusionnés et lignes de total
