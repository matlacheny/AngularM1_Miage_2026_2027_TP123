# Afterburner ✈️

**Le réseau social des passionnés d'aviation militaire et de blindés.**
Partager ses sons de moteurs, ses photos et ses vidéos de meetings, en public, avec ses amis ou en privé, autour de fiches véhicules vérifiées par Wikipédia et Wikidata.

Mini-projet du module *Technologies Web* (TP4) · M1 MIAGE 2026-2027 · **Mattéo Lacheny**

`Angular 22` · `Node.js / Express 5` · `MongoDB Atlas / Mongoose 9` · `Wikipédia / Wikidata`

---

## 🎬 Vidéo de démonstration

[![Vidéo de démonstration d'Afterburner](docs/readme/miniature.jpg)](https://github.com/matlacheny/AngularM1_Miage_2026_2027_TP123/releases/download/demo-video/Afterburner_presentation.mp4)

**▶ [Regarder la vidéo (MP4, 5 min 49)](https://github.com/matlacheny/AngularM1_Miage_2026_2027_TP123/releases/download/demo-video/Afterburner_presentation.mp4)** · [page de la release](https://github.com/matlacheny/AngularM1_Miage_2026_2027_TP123/releases/tag/demo-video)

La démo est filmée sur l'application réelle : backend Express, base MongoDB Atlas, trois comptes différents. Un panneau affiche en direct chaque requête reçue par l'API avec son code HTTP. On y voit donc que rien n'est simulé côté frontend : publication, rechargement de la page, refus d'une fiche « Tour Eiffel » (422), 404 pour un membre hors escadrille, 401 sans jeton, partage puis arrêt du partage.

---

## L'idée

Le sujet proposait un mini réseau social de partage de fichiers multimédia. Afterburner l'applique à une communauté précise : les passionnés qui enregistrent le décollage d'un Rafale ou photographient un char Leclerc au défilé.

| | |
|---|---|
| **Partage multimédia** | Sons, photos et vidéos publiés dans un fil, avec J'aime, commentaires et notifications |
| **Réseau social** | L'« escadrille » (amis) : inviter, accepter, retirer ; activité des amis ; profils |
| **Visibilité fine** | Public, Escadrille ou Privé, plus un partage ciblé d'un média privé, révocable à tout moment |
| **Fiches véhicules** | Créées par les membres, remplies automatiquement depuis Wikipédia et Wikidata, refusées si ce n'est pas un véhicule |
| **Recherche** | Par véhicule (nom ou alias), titre ou auteur, filtrable par type, plus un bloc « Derniers ajouts » |

<p align="center">
  <img src="docs/readme/fil.jpg" width="49%" alt="Fil d'actualité avec une photo publiée pour l'escadrille">
  <img src="docs/readme/fiche-leclerc.jpg" width="49%" alt="Fiche Char Leclerc créée depuis Wikipédia">
</p>

---

## Ce qui rend le projet original

### 1. Des fiches véhicules validées par Wikidata, pas par l'utilisateur
Quand un membre veut créer la fiche « Char Leclerc », le backend :
1. cherche les articles Wikipédia candidats (recherche plein texte, puis autocomplétion par titres si besoin, pour retrouver « mig29 ») ;
2. interroge **Wikidata en SPARQL** pour vérifier que l'élément est bien une sous-classe d'avion, d'hélicoptère, de char ou de blindé ;
3. récupère le résumé, la photo, les pays d'origine et leurs drapeaux.

« Tour Eiffel » est donc **refusée (422)** par l'API, et non par Angular. Le résolveur classe les candidats **en parallèle par lots de 5** (limite Wikidata par IP) et répond dès que le meilleur candidat est confirmé. Il intègre aussi un garde-fou : si un candidat plus pertinent n'a pas répondu, on ne retient pas un autre véhicule qui n'a pas la bonne désignation. Avant ce garde-fou, « Mig 29 » pouvait donner… un MiG-15. Si Wikidata est trop lent, la réponse est **503 « réessayez »**, jamais une mauvaise fiche.

### 2. Une seule règle de droits, appliquée partout côté serveur
Toute lecture passe par `canAccess(viewer, media, friendIds)` (`backend/src/access.js`), une fonction pure testée unitairement. Son équivalent en requête MongoDB, `accessFilter`, est vérifié par des tests de concordance. Le fil, la recherche, le post seul, les J'aime, les commentaires, les profils et les fichiers appliquent exactement la même règle.
- Une ressource invisible répond **404 et non 403** : on ne révèle même pas qu'un post privé existe.
- Les droits sont **revérifiés à chaque lecture** : arrêter un partage, ou retirer un ami, coupe l'accès immédiatement.

### 3. Lecture vidéo en streaming sécurisé
Les balises `<video>` et `<audio>` ne peuvent pas envoyer d'en-tête `Authorization`. Plutôt que de télécharger une vidéo de 100 Mo en Blob, l'API délivre une **URL signée** valable 10 minutes, limitée à un seul média et à la seule lecture (`scope: "stream"`). Le middleware d'authentification refuse ce jeton partout ailleurs. Le fichier est servi avec les **requêtes `Range` → 206 Partial Content** : la vidéo démarre tout de suite et on peut s'y déplacer. Le jeton est masqué dans les logs HTTP.

### 4. Des données de démonstration réelles et vérifiées
Le script `npm run seed` remplit la base avec 20 membres, environ 70 fiches et **plus de 400 vrais médias sous licence libre**, crédités dans chaque post. Une première version cherchait les photos par nom sur Wikimedia Commons et ramenait des homonymes : un caracal (le félin) pour l'hélicoptère Caracal, un phacochère pour l'A-10 « Warthog », la révolte des Boxers pour le blindé Boxer… Le script utilise désormais la propriété Wikidata **« dépeint » (P180)**. Les sons sont des listes vérifiées à la main (Commons, Freesound CC0 / CC BY, bandes son extraites avec ffmpeg).

### 5. Une interface soignée, d'après des maquettes Figma
Thème sombre « hangar », bandeaux aux drapeaux du pays d'origine (un véhicule multinational les montre tous, en bandes obliques), silhouettes par catégorie quand il n'y a pas de photo, et J'aime optimistes qui reviennent en arrière si le serveur refuse.

<p align="center">
  <img src="docs/readme/commentaire.jpg" width="49%" alt="Camille aime et commente le post de Demo">
  <img src="docs/readme/notifications.jpg" width="49%" alt="Notifications reçues par l'auteur du post">
</p>

---

## Architecture

```
┌──────────────────────┐   /api (JSON, JWT)   ┌───────────────────────────┐  Mongoose  ┌──────────────────┐
│  Angular 22          │ ───────────────────▶ │  Node.js · Express 5      │ ─────────▶ │  MongoDB Atlas   │
│  standalone, signals │                      │  auth JWT · Multer        │            │  User Media Post │
│  intercepteur JWT    │ ◀─────────────────── │  canAccess / accessFilter │            │  Comment Vehicle │
│  guards, RxJS        │  URL signée + Range  │  routes media, posts,     │            │  Friendship      │
│  localhost:4200      │                      │  friends, vehicles, users,│            │  Notification    │
└──────────────────────┘                      │  notifications            │            └──────────────────┘
                                              │  localhost:3000           │   HTTPS    ┌──────────────────┐
                                              └───────────────────────────┘ ─────────▶ │ Wikipédia        │
                                                                                       │ Wikidata (SPARQL)│
                                                                                       └──────────────────┘
```

- **Frontend** (`frontend-starter/`) : composants standalone, signals, formulaires réactifs, intercepteur qui ajoute le jeton, guard sur les routes privées, upload avec barre de progression, publication en deux requêtes enchaînées (`switchMap`).
- **Backend** (`backend/`) : Express 5, Mongoose 9, Multer (limites par type : son 25 Mo, photo 10 Mo, vidéo 100 Mo, vérifiées par le serveur), gestionnaire d'erreurs central, index uniques (un seul lien d'amitié par paire de membres, via `pairKey`), J'aime idempotents (`$addToSet` / `$pull`).
- Toutes les routes sont documentées dans [`API_CONTRACT.md`](API_CONTRACT.md).

---

## Lancer le projet

Prérequis : Node.js 22 ou plus récent, et une base MongoDB Atlas (voir [`ATLAS_SETUP.md`](ATLAS_SETUP.md)).

```bash
# Backend
cd backend
cp .env.example .env      # renseigner MONGODB_URI et JWT_SECRET
npm install
npm run seed              # facultatif : membres, fiches et médias de démonstration
npm start                 # http://localhost:3000

# Frontend (autre terminal)
cd frontend-starter
npm install
npm start                 # http://localhost:4200
```

Comptes de démonstration : `demo@example.com` / `Demo1234!`. Après `npm run seed`, il y a aussi 20 membres en `prenom.nom@afterburner.seed` / `Afterburner2026!` (par exemple `camille.martin@afterburner.seed`).

---

## Tests

| Suite | Commande | Résultat (30/11/2026) |
|---|---|---|
| Backend | `cd backend && npm test` | **146 tests, 146 réussis** |
| Frontend | `cd frontend-starter && npm test` | **124 tests, 124 réussis** (24 fichiers) |

Chaque nouvelle fonctionnalité a ses tests : règles d'accès, invitations et partages, résolveur Wikipédia (candidat lent, quota 429, réponse coupée), recherche (regex échappée), composants Angular (J'aime optimiste, compositeur, escadrille, recherche…).

---

## Documentation

- [`REPORT.md`](REPORT.md) : rapport complet, étape par étape (fonctionnalités, choix techniques, écarts avec les maquettes, bugs corrigés, tests).
- [`API_CONTRACT.md`](API_CONTRACT.md) : endpoints, authentification et formats échangés.

## Découpage et suite

| Étape | Contenu | État |
|---|---|---|
| 1 | Médias multi-types, visibilité, règle d'accès, streaming | ✅ |
| 2 | Fiches véhicules validées par Wikipédia / Wikidata | ✅ |
| 3 | Fil d'actualité, J'aime, commentaires, profil | ✅ |
| 4 | Recherche et « Derniers ajouts » | ✅ |
| 5 | Escadrille et partage ciblé révocable | ✅ |
| 6 | Activité de l'escadrille et notifications | ✅ |
| 7 | Lecteur WebAudio : forme d'onde, spectrogramme, vu-mètres | 🔜 |
| 8 | Effets audio et comparaison A/B de deux moteurs | 🔜 |

---

<sub>Projet réalisé à partir du package étudiant « Guitar Practice Cloud » du cours de Michel Buffa. Médias de démonstration sous licences libres, crédités dans chaque publication. Musique de la vidéo : arrangement de la *Chanson de l'oignon* (air traditionnel, vers 1800).</sub>
