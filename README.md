# Plomberie Roy & Fils — site web bidon

Site web statique (HTML/CSS) pour le persona fictif **Plomberie Roy & Fils** (Granby, commercial multilogement).

**But unique :** donner au scraper Aria du contenu réaliste à crawler pendant la création du compte client via le partner program (feature "Créer un nouveau client"). Persona intentionnellement différent de Tremblay pour stress-tester.

## Contenu

- `index.html` — Accueil (hero + spécialités + zone + 3 différenciateurs)
- `services.html` — Détails des 6 services commerciaux + plages tarifaires plus élevées
- `a-propos.html` — JF Roy, équipe (2 compagnons + apprenti + Lucie) + zone + valeurs
- `contact.html` — Coordonnées + 5 FAQs (style technique/pro, vouvoiement)
- `style.css` — Style professionnel, palette navy + gold accent

## Différences intentionnelles vs Tremblay (pour stress-test Aria)

| | Tremblay | Roy & Fils |
|---|---|---|
| Ville | Magog (819) | Granby (450) |
| Focus | Résidentiel | Commercial multilogement |
| Taille | 2 personnes | 4 personnes |
| Ton du site | Chaleureux (tutoiement) | Pro (vouvoiement) |
| Palette | Bleu + orange chaleureux | Navy + gold professionnel |
| Heures urgence | 24/7 mais "préfère pas 22h-6h" | 24/7 vrai |
| Prix | Résidentiel standard | 50-100% plus élevés |
| FAQs | 10 (incluant urgence gaz) | 5 (orientées commercial) |

## Déployer sur GitHub Pages

```bash
# Depuis ce dossier
cd /Users/koa/Desktop/AI_folder_koa/AI_receptionist/AI_plombier/plomberie_test_sites/plomberie-roy-fils

# Init repo local
git init -b main
git add .
git commit -m "Initial site"

# Créer le repo sur GitHub via gh CLI (assume gh auth login déjà fait)
gh repo create plomberie-roy-fils --public --source=. --remote=origin --push

# Activer GitHub Pages
gh api -X POST /repos/<TON-USERNAME>/plomberie-roy-fils/pages \
  -f source[branch]=main -f source[path]=/
```

URL résultante : `https://<TON-USERNAME>.github.io/plomberie-roy-fils/`

## Utiliser avec Aria

1. Dans le formulaire "Créer un nouveau client" du partner dashboard Aria
2. Coller l'URL GitHub Pages dans le champ "Site web"
3. Aria scrape automatiquement le contenu et pré-remplit l'agent
4. Observer ce que le scraper extrait
5. **Comparer au Test #1 Tremblay** — c'est l'objectif du dual-site test

## Notes

- Tous les numéros de téléphone, adresses, prix sont fictifs (mais réalistes pour persona plombier commercial Estrie)
- Le numéro `450-555-0202` est valide en tant que numéro fictif (préfixe 555 réservé)
- L'adresse `1245 rue Principale, Granby QC` est fictive
- Aucune image, aucune dépendance externe — pur HTML/CSS, charge instantanément
