# Instructions pour traiter une issue "Ajouter un événement"

## Contexte

Quand quelqu'un crée une issue via le template `add-event.yml`, cette procédure permet de créer le fichier d'événement correspondant.

## Données à extraire de l'issue

L'issue contient les champs suivants :
- **event-title** : Titre de l'événement
- **community** : Nom de la communauté organisatrice (dropdown)
- **event-date** : Date et heure au format `YYYY-MM-DD HH:MM`
- **event-link** : URL d'inscription à l'événement
- **event-description** : Description de l'événement
- **event-location** : Nom du lieu (optionnel)
- **event-address** : Adresse complète (optionnel)
- **event-image** : URL d'une image (optionnel)

## Étapes pour créer l'événement

### 1. Trouver le slug de la communauté

Mapper le nom de communauté vers son slug en consultant `_groups/` :

| Nom (dropdown) | Slug |
|----------------|------|
| AFUP Toulouse | afup-toulouse |
| Agile Toulouse | agile |
| AI-ficionados | aificionados |
| Artilect FabLab | artilect |
| AWS User Group Toulouse | aws |
| C++ Toulouse | cpp |
| Devops & Cloud Toulouse | devops-cloud |
| Embedded Meetup Toulouse | embedded |
| FLUPA Toulouse | flupa |
| GDG Toulouse | gdg |
| IA Innovateurs Toulouse | ia-innovateurs |
| JS & Co Toulouse | js-and-co |
| JUG Toulouse | jug |
| La "Toul Box" du Cloud Natif | toulbox |
| MTG:Toulouse | mtg |
| MUG Toulouse | mug-toulouse |
| Occitanie Open Source | occitanie-open-source |
| OpenStreetMap Toulouse | osm |
| Postgres Toulouse | postgres |
| Python Toulouse | python |
| Rust Toulouse | rust |
| Swift Toulouse | swift |
| Tech a Break | tech-a-break |
| Tech Speak'her | tech-speak-her |
| Tetalab | tetalab |
| Toulouse Data Science | tds |
| Toulouse Data-Viz | dataviz |
| Toulouse DevOps | devops |
| Toulouse Game Dev | tgd |
| Toulouse Ruby and Friends | ruby |
| WordPress Toulouse | wordpress-toulouse |

### 2. Générer l'eventId

Format : `manual-{timestamp}` où timestamp = Unix timestamp en secondes

Exemple : `manual-1709740200` (généré au moment de la création)

Alternative : utiliser un UUID court si préféré

### 3. Formater la date

À partir de `event-date` (ex: `2026-03-15 18:30`) :
- **dateIso** : `2026-03-15 18:30` (tel quel)
- **dateFr** : Convertir en français (ex: `"dimanche 15 mars"`)
  - Jours : lundi, mardi, mercredi, jeudi, vendredi, samedi, dimanche
  - Mois : janvier, février, mars, avril, mai, juin, juillet, août, septembre, octobre, novembre, décembre
  - Le zero-padding des jours (ex: `"07 mars"`) n'est pas requis — `dateFr` est purement utilisé pour l'affichage
- **timeFr** : `'18:30'` (entre quotes simples pour le YAML)
- **datePublished** : Date/heure actuelle au format `YYYY-MM-DD HH:MM` — **doit être passée ou présente** (jamais dans le futur, le feed Atom l'exige)

### 4. Créer le fichier `_events/{date}-{slug}-{eventId}.html` (ou `.md`)

**Nom du fichier :** `_events/2026-03-15-{community-slug}-{eventId}.html` (recommandé) ou `_events/2026-03-15-{community-slug}-{eventId}.md`

> ⚠️ **Important :** L'`eventId` dans le front matter doit correspondre exactement au segment après `{groupId}-` dans le nom de fichier. Par exemple, pour `_events/2026-03-15-js-and-co-manual-1709740200.html` (ou `.md`), l'`eventId` doit être `manual-1709740200`.

**Contenu :**

```yaml
---
eventId: {eventId}
groupId: {community-slug}
title: "{event-title}"
community: "{community-name}"
datePublished: {current-datetime}
dateIso: {event-date}
dateFr: "{date-in-french}"  # ex: "dimanche 15 mars" ou "samedi 7 mars" (affichage seul)
timeFr: '{time}'
place: "{event-location}"
placeAddr: "{event-address}"
link: {event-link}
---
{description-as-html}
```

Si une image est fournie dans l'issue, ajouter une ligne `img` dans le front matter :

```yaml
img: {event-image}
```

**Notes importantes :**
- Entourer le titre de guillemets doubles si contient `:` ou caractères spéciaux
- `timeFr` doit être entre quotes simples (`'18:30'`)
- Convertir la description en HTML (paragraphes → `<p>`, listes → `<ul>/<li>`, etc.)
- **`datePublished` :** doit être une date passée ou présente (jamais dans le futur). Le feed Atom n'inclut que les événements dont le `datePublished` ≤ date de build. Utiliser la date et heure actuelles.
- **`place` et `placeAddr` :** ces deux champs doivent toujours apparaître ensemble. Si le lieu est connu, remplir les deux. Si inconnu, inclure les deux avec des chaînes vides (`place: ""` et `placeAddr: ""`).
- Si pas d'image fournie, omettre le champ `img:`

### 5. Télécharger l'image de l'événement

> ⚠️ **Obligatoire :** Le site utilise en priorité une image locale dans `event-imgs/`. Le feed Atom et l’outil orgas (`orgas.html`) ne disposent d’aucun fallback : sans ce fichier local, la miniature sera cassée dans ces vues. Sur la page HTML principale, les cartes d’événements peuvent tomber en repli sur l’URL distante `img:`, mais il ne faut pas compter sur ce fallback : l’image locale reste requise.

Le nom du fichier image suit la convention : `event-imgs/{YYYY-MM-DD}-{groupId}-{eventId}.webp`

```bash
# Télécharger et convertir en WebP
wget -O /tmp/event-image.jpg "{event-image-url}"
convert /tmp/event-image.jpg event-imgs/{YYYY-MM-DD}-{groupId}-{eventId}.webp

# Exemple concret :
# wget -O /tmp/event-image.jpg "https://example.com/workshop.jpg"
# convert /tmp/event-image.jpg event-imgs/2026-03-15-js-and-co-manual-1709740200.webp
```

Si aucune image n'est fournie dans l'issue, chercher sur la page de l'événement ou utiliser le logo de la communauté depuis `groups-imgs/{groupId}.jpg` comme source.

### 6. Formater la description en HTML

Convertir le texte brut/markdown en HTML basique :
- Paragraphes vides → séparation en `<p>` tags
- Listes à puces (`- item`) → `<ul><li>item</li></ul>`
- Liens → `<a href="URL">texte</a>`
- Gras (`**text**`) → `<strong>text</strong>` (si markdown détecté)
- Italique (`*text*`) → `<em>text</em>` (si markdown détecté)

Classe recommandée : `<p class="mb-4">` pour l'espacement

### 7. Créer la Pull Request

**Titre :** `Add event: {event-title}`

**Description :**
```markdown
Adds manual event "{event-title}" to the calendar.

**Event details:**
- Community: {community-name}
- Date: {dateFr} à {timeFr}
- Location: {event-location} ({event-address})
- Registration: {event-link}

**Changes:**
- ✅ Created `_events/{filename}.html` (or `.md`)
- ✅ Added `event-imgs/{YYYY-MM-DD}-{groupId}-{eventId}.webp`

Closes #{issue-number}
```

**Labels :** `event`

## Validation

Avant de créer la PR, vérifier :
- [ ] La date est dans le futur (events passés ne s'affichent pas)
- [ ] Le slug de communauté existe dans `_groups/`
- [ ] Le format de date est correct (`YYYY-MM-DD HH:MM`)
- [ ] `datePublished` est une date passée ou présente (jamais dans le futur)
- [ ] `eventId` correspond exactement au segment après `{groupId}-` dans le nom de fichier
- [ ] `place` et `placeAddr` sont tous les deux présents (même si vides)
- [ ] L'image locale existe dans `event-imgs/{YYYY-MM-DD}-{groupId}-{eventId}.webp`
- [ ] Le fichier YAML front matter est valide (quotes, indentation)
- [ ] La description HTML est bien formée (tags fermés)
- [ ] Jekyll build réussit : `jekyll build`
- [ ] L'événement apparaît sur `http://localhost:4000`

## Commandes utiles

```bash
# Générer un Unix timestamp
date +%s

# Tester le build Jekyll
jekyll build

# Vérifier qu'un événement apparaît
grep "{event-title}" _site/index.html

# Formater une date en français (avec date command Linux)
date -d "2026-03-15" "+%A %d %B" | sed 's/Monday/lundi/; s/Tuesday/mardi/; ...'
```

## Exemple complet

**Issue contenant :**
- event-title: "Workshop React avancé"
- community: "JS & Co Toulouse"
- event-date: "2026-03-15 14:00"
- event-link: "https://www.eventbrite.com/e/workshop-react"
- event-description: "Venez apprendre React ! Au programme : hooks, context, suspense."
- event-location: "La Cantine Toulouse"
- event-address: "27 Rue d'Aubuisson, 31000 Toulouse"
- event-image: "https://example.com/workshop.jpg"

**Résultat :**

**Fichier :** `_events/2026-03-15-js-and-co-manual-1709740200.html` (or `.md`)

```yaml
---
eventId: manual-1709740200
groupId: js-and-co
title: "Workshop React avancé"
community: "JS & Co Toulouse"
datePublished: 2026-02-21 21:30
dateIso: 2026-03-15 14:00
dateFr: "dimanche 15 mars"
timeFr: '14:00'
place: "La Cantine Toulouse"
placeAddr: "27 Rue d'Aubuisson, 31000 Toulouse"
link: https://www.eventbrite.com/e/workshop-react
img: https://example.com/workshop.jpg
---
<p class="mb-4">Venez apprendre React ! Au programme : hooks, context, suspense.</p>
```

**Image :** `event-imgs/2026-03-15-js-and-co-manual-1709740200.webp` (téléchargée depuis l'URL de l'image)

**PR Title:** `Add event: Workshop React avancé`

**PR Body:**
```markdown
Adds manual event "Workshop React avancé" to the calendar.

**Event details:**
- Community: JS & Co Toulouse
- Date: dimanche 15 mars à 14:00
- Location: La Cantine Toulouse (27 Rue d'Aubuisson, 31000 Toulouse)
- Registration: https://www.eventbrite.com/e/workshop-react

**Changes:**
- ✅ Created `_events/2026-03-15-js-and-co-manual-1709740200.html` (or `.md`)
- ✅ Added `event-imgs/2026-03-15-js-and-co-manual-1709740200.webp`

Closes #123
```

## Notes importantes

### Événements manuels vs automatiques

- **Événements Meetup** : Ne PAS créer d'issue, ils sont synchronisés automatiquement par `.github/workflows/update.cs`
- **Événements ponctuels** : Utiliser cette procédure
- **Événements récurrents non-Meetup** : Envisager d'ajouter un scraper dans `update.cs` plutôt que de créer manuellement

### Format de l'eventId

Utiliser `manual-{timestamp}` pour garantir l'unicité et distinguer des événements Meetup (`meetup-12345678`) et TGD (`tgd-YYYY-MM-DD`).
