# LaFacette · Ikigai App — Spec & Handoff

> Document de transmission pour passer le prototype HTML à un vrai produit.
> À donner tel quel à Claude Code (ou tout dev) avec le fichier `ikigai-app.html`.

---

## 1. Vision produit

**LaFacette Ikigai** est une web app d'introspection guidée qui aide les multipotentiels — coachs, consultants, dirigeants, créateurs — à transformer leurs multiples facettes en une valeur unique et un positionnement de marque personnelle activable.

Tagline officielle : **« Trouve ta valeur unique et active toutes tes facettes. »**

Le questionnaire est inspiré de l'ikigai japonais (4 dimensions classiques) **enrichi par 2 facettes propres à la méthode LaFacette** : ton entourage (réseau / unfair advantage) et tes inspirations (vision de vie).

À la fin, l'utilisateur reçoit une lecture personnalisée + un choix de 5 directions professionnelles ancrées dans les vraies tendances marché 2026, et peut télécharger un PDF de plan d'action prêt à activer dans Claude / ChatGPT / Perplexity.

**Positionnement vs concurrence** : pas un quiz de personnalité. Une vraie boussole stratégique qui transforme l'introspection en plan d'action marché.

---

## 2. Personas cibles

Tirés du brand book LaFacette :

1. **CEO PYME** (Julián Lafuente, 40+) — veut être leader d'opinion, atteindre la cabeza visible. Frein : temps, ne sait pas par où commencer.
2. **Directeur·trice expérimenté·e** (Albert Serrano, 40+, CEO/CMO/CFO) — bon discours, beaucoup à dire, mais marque personnelle non structurée.
3. **Coach / formateur / mentor** (Hannes Chopra) — expertise complexe à vulgariser en contenu impactant. A besoin de marque qui incarne son approche transformateur.
4. **Multipotentiel·le en transition** — beaucoup de facettes, sentiment de dispersion. Veut transformer ça en avantage compétitif.

---

## 3. Identité de marque LaFacette

### Logo
Logo recréé en SVG dans le prototype. Structure :
- `La` en *Sansita Swashed* italique, style script chaleureux
- `facette` en *Sansita* 800 (chunky bold), tout en bas-de-casse
- Le « **a** » de facette surligné en jaune signature (highlight rectangle arrondi 4px)

À remplacer par le vrai fichier logo SVG/PNG quand on l'a.

### Palette couleurs
```
--ink:         #2a2618   (très sombre, presque noir chaud)
--ink-soft:    #574e36
--ink-mute:    #8a8266
--cream:       #f5efdf   (fond principal)
--cream-2:     #ebe3cc
--cream-deep:  #ddd2b2
--line:        #d9cfb5
--olive:       #5a6432   (vert olive profond, expertise)
--olive-soft:  #8a9156
--sage:        #b8c088
--brown:       #7b5a42   (brun chaud)
--yellow:      #e8d11f   (jaune signature LaFacette)
--yellow-bright: #f4e61a
--yellow-soft: #f7eda3
```

### Couleurs par facette
- `good` (Ce que tu sais faire) → `#5a6432` olive
- `love` (Ce que tu aimes faire) → `#e8d11f` jaune signature
- `paid` (Ce pour quoi tu peux être payé) → `#7b5a42` brun
- `need` (Ce dont le monde a besoin) → `#8a9156` olive doux
- `network` (Ton entourage) → `#c97a52` terracotta
- `vision` (Tes inspirations) → `#d4a843` ocre doré

### Typographie
Toutes via Google Fonts :
- **Sansita** (display, 700 et 800) — titres
- **Sansita Swashed** (italique, 500/700) — accents script (logo, mots-clés)
- **Saira** (400 à 700) — corps de texte

### Ton de voix
- Tutoiement systématique
- Mélange ES / FR / EN naturel (la marque est bilingue Barcelona ⇄ Belfort)
- Verbe phare : **« activer »** (Activate every side of your brand)
- Vocabulaire : « facettes », « valeur unique », « marque personnelle », « unfair advantage »
- Quote signature (footer) : *« La magia ocurre cuando todo lo que eres empieza a trabajar en la misma dirección. »*
- Slogan en V.O. : *« Don't just create a personal brand; build your reputation. »*
- L'étoile `★` comme petit marqueur visuel devant les CTA

### Eléments graphiques
- Surlignages au crayon jaune autour des mots clés
- Trame grille subtile en background (texture multi-facettes)
- Cards blanches avec ombre douce, bords arrondis 14-22px
- Boutons pill (radius 999px), couleur jaune pour CTA principaux, noir pour secondaires

---

## 4. Méthode : 6 facettes

Ordre canonique fixé avec Marine :

| # | Clé interne | Libellé FR | Nb questions |
|---|---|---|---|
| 01 | `good` | Ce que tu sais faire | 10 |
| 02 | `love` | Ce que tu aimes faire | 10 |
| 03 | `paid` | Ce pour quoi tu peux être payé | 10 |
| 04 | `need` | Ce dont le monde a besoin | 10 |
| 05 | `network` | Ton entourage | 5 |
| 06 | `vision` | Tes inspirations | 5 |
| **Total** | | | **50** |

---

## 5. Les 50 questions (FR — versions EN/ES dans le fichier HTML)

### Facette 01 — Ce que tu sais faire (10)
1. Quels compliments reviennent le plus souvent dans ta vie (perso, pro, amis) ? Sois précis·e. *(hint : pas « je suis sympa » — plutôt « on me dit toujours que je vulgarise bien »)*
2. Quelles qualités, forces ou dons les gens t'associent naturellement — même quand tu n'es pas dans la pièce ?
3. Qu'est-ce qui est facile pour toi, mais que tu vois d'autres galérer à faire ?
4. Si je demandais à tes 3 meilleur·e·s ami·e·s ce que tu fais mieux que personne, que diraient-ils·elles ?
5. Décris une réussite dont tu es particulièrement fier·e. Quelles compétences as-tu mobilisées ?
6. Quelles tâches accomplis-tu sans effort, alors qu'elles semblent compliquées pour d'autres ?
7. Quelles compétences techniques as-tu développées (langues, outils, méthodes, expertises) ?
8. Quelles compétences "humaines" sont tes plus grandes forces ?
9. Quel rôle prends-tu naturellement dans un groupe ou une équipe ?
10. Dans quel domaine es-tu vu·e comme une référence dans ton entourage ?

### Facette 02 — Ce que tu aimes faire (10)
1. Décris une activité qui te fait perdre la notion du temps. *(hint : moments où tu lèves les yeux et 3h sont passées)*
2. Quand tu étais enfant, qu'est-ce que tu rêvais de faire ou de devenir ? Pourquoi ?
3. Sur quels sujets pourrais-tu lire, écouter ou apprendre pendant des heures ?
4. Quel type de problèmes adores-tu résoudre ?
5. Si tu avais une semaine totalement libre — sans contrainte d'argent ni regard extérieur — comment l'occuperais-tu ?
6. Avec quel type de personnes te sens-tu le plus vivant·e, le plus toi ?
7. Quels contenus consommes-tu spontanément ? Qu'est-ce qu'ils ont en commun ?
8. Quelle est la dernière fois où tu t'es dit "wow, je veux faire ça" ?
9. Quels environnements te donnent de l'énergie ? Lesquels te la prennent ?
10. Si tu pouvais enseigner gratuitement une seule chose au monde, ce serait quoi — et à qui ?

### Facette 03 — Ce pour quoi tu peux être payé (10)
1. Quels services ou compétences les gens t'ont déjà proposé de te payer, même indirectement ?
2. Quels secteurs, métiers ou industries t'attirent le plus en ce moment ?
3. Quel modèle de revenus te correspondrait : salariat, freelance, entreprise, créateur, investisseur, autre ?
4. Quel niveau de revenus annuel serait "suffisant" pour toi ? Et idéal ?
5. Quel type de clients adorerais-tu servir ?
6. Quelles compétences pourrais-tu monétiser dès demain, sans formation supplémentaire ?
7. Quelles compétences serais-tu prêt·e à développer pour ouvrir de nouveaux marchés ?
8. Quels formats d'offre te plaisent : 1-to-1, formation, produit, communauté, abonnement, contenu, événements ?
9. Quel rapport entretiens-tu avec l'argent ? Qu'est-ce qui le bloque, qu'est-ce qui le facilite ?
10. Dans quels lieux ou géographies aimerais-tu exercer ?

### Facette 04 — Ce dont le monde a besoin (10)
1. Quel problème dans le monde t'indigne profondément ?
2. Si tu avais une baguette magique, quel changement opérerais-tu dans la société ?
3. Quelle cause es-tu prêt·e à défendre sans hésiter ?
4. Quel type de personnes aimerais-tu aider en priorité ? Décris-les avec précision.
5. Quel "vide" perçois-tu dans ton entourage, ton secteur, ta ville ?
6. Quels comportements humains aimerais-tu transformer ? Pourquoi ?
7. Quelles injustices voudrais-tu réparer ?
8. Quels besoins as-tu personnellement rencontrés et auxquels tu n'as pas trouvé de réponse satisfaisante ? *(hint : souvent, là où tu as souffert d'un manque, il y a un marché à créer)*
9. Si tu devais laisser une trace après toi, quelle serait-elle ?
10. Quelle conversation manque-t-il selon toi dans le débat public ou dans ton industrie ?

### Facette 05 — Ton entourage (5)
1. Quel est ton "unfair advantage" — l'avantage que tu as et que peu d'autres ont (réseau, contexte, formation, expérience, accès) ?
2. Connais-tu quelqu'un de bien placé (mentor, ancien collègue, ami, famille) qui pourrait t'ouvrir une porte importante ? Qui, et pour quoi ?
3. Autour de quoi (sujet, secteur, mission) ton réseau s'est-il naturellement construit jusqu'ici ?
4. Quels experts, créateurs ou personnes inspirantes pourrais-tu approcher dès demain (DM, café, événement) ?
5. Quelles communautés (en ligne ou IRL) sont déjà actives autour de ton sujet, et où pourrais-tu prendre la parole ?

### Facette 06 — Tes inspirations (5)
1. Décris ta journée idéale, du réveil au coucher. Sois précis·e. *(hint : ferme les yeux et raconte la scène comme un film, minute par minute)*
2. Dans 5 ans, à quoi ressemble ton matin parfait ? Le lieu, la lumière, les gens, l'énergie ?
3. Quels types de personnes voudrais-tu avoir comme ami·e·s proches et comme entourage quotidien ?
4. Quels clients adorerais-tu attirer ? Décris-les comme des personnages.
5. Si tu n'avais aucune limite (argent, lieu, peur), à quoi ressemblerait ta vie dans 10 ans ? Raconte la scène.

---

## 6. Base de tendances marché 2026 (14 entrées)

Chaque entrée a : `id`, `category`, `title`, `desc`, `roles[]`, `keywords[]` (utilisés pour matcher les réponses utilisateur).

1. **AI Engineering & déploiement** — +1,3 M de rôles via LinkedIn
2. **Stratégie & gouvernance IA en entreprise** — +70% YoY AI literacy
3. **Économie verte & climat** — +11,3%/an green hires
4. **Techniciens énergies renouvelables** — +50% projeté sur 10 ans
5. **Santé mentale & accompagnement** — 1 Md+ personnes affectées
6. **Économie du soin & vieillissement** — 2,1 Md de 60+ d'ici 2050
7. **Creator economy** — $250 Md+ marché, 48% solo
8. **Marque personnelle & thought leadership** — explosion
9. **Solopreneuriat (record 2026)** — 29,8 M aux US, 77% profitables an 1
10. **Communication exécutive & médiation** — soft skills premium
11. **Marques engagées & seconde main** — Gen Z + impact
12. **Formation continue & upskilling** — 39% skills transformés d'ici 2030
13. **Agriculture régénérative & food tech** — +34 M emplois
14. **Fintech & financial literacy**

Sources : WEF Future of Jobs Report 2025, LinkedIn Skills/Jobs on the Rise 2026, McKinsey, OMS, Deloitte/Euromonitor, Green Careers Hub, Stan.store creator economy report, IMF aging report.

---

## 7. User flow complet

```
Welcome
  ↓
[6 dimensions séquentielles]
  Dim intro → Q1 → Q2 → ... → QN → Dim suivante
  (Chaque question : tab Écrire OU tab Voice note avec Web Speech API)
  ↓
Formulaire (entre dernière Q et résultats)
  Prénom, Nom, Email, Géographie (chips + texte libre), Consentement newsletter
  ↓
Résultats
  - Diagramme ikigai 4 cercles + 2 satellites (entourage / inspirations)
  - Bloc par facette : keywords extraits + accès au détail des réponses
  - 4 cartes d'intersection (passion×expertise, expertise×marché, mission×marché, réseau×vision)
  - 5 DIRECTIONS cliquables (top 5 tendances matchées)
    → Click → Modal :
      • Pourquoi cette direction te correspond
      • Brief de recherche dédié (avec social listening, géo, structure de livrables)
      • Copier brief / Ouvrir dans Claude / ChatGPT / Perplexity
      • Télécharger plan d'action PDF (html2pdf.js)
  - Brief global (vue d'ensemble 6 facettes)
  - CTA Calendly (réserver appel découverte)
  - Export JSON, Imprimer, Recommencer
```

---

## 8. Les 5 directions activables — logique

Algorithme actuel : matching keywords entre l'ensemble des réponses utilisateur et le tableau `keywords[]` de chaque tendance. Top 5 par score. Si score = 0 → quand même affiché (inspiration générale).

Chaque direction génère un **brief personnalisé** qui contient :
- Mission (analyste de marché expert pour cette direction spécifique)
- Direction choisie + description
- Profil complet 6 facettes (questions + réponses)
- **Bloc social listening obligatoire** (voir §9)
- Livrables structurés :
  1. Panorama marché
  2. Client idéal (2-3 personas)
  3. Concurrence & positionnement
  4. Offre & business model
  5. Plan d'action 30/60/90 jours
  6. Ressources (formations, outils, comptes à suivre, communautés)

---

## 9. Le brief de recherche — Social listening (consigne renforcée)

Bloc injecté dans tous les briefs (global + chaque direction) :

> MARCHÉ GÉOGRAPHIQUE CIBLE : {user.geo}
>
> EXIGENCE DE RECHERCHE (très important) :
> Ne te contente PAS des rapports génériques. Fais une étude marché APPROFONDIE et ANCRÉE DANS LE RÉEL :
> - Rapports globaux : WEF, LinkedIn, BLS, Eurostat, France Travail, McKinsey, études sectorielles.
> - Réseaux sociaux & social listening : lis les articles ET les posts LinkedIn des gens du métier, lis les fils Reddit pertinents (subreddits du secteur), regarde les vidéos YouTube et lis leurs commentaires, parcours Instagram/TikTok des acteurs du domaine.
> - Lis les COMMENTAIRES (LinkedIn, Reddit, YouTube, avis clients, forums) pour capter les vraies douleurs, les objections, le vocabulaire exact des gens et les manques.
> - Cite des exemples réels : entreprises, créateurs, offres, prix pratiqués, posts viraux, débats en cours.
> Adapte tout au marché géographique ci-dessus (réglementation, salaires, acteurs locaux, langue, culture).

Versions en EN et ES dans le fichier.

---

## 10. PDF Plan d'action

Généré côté client via **html2pdf.js** (CDN cdnjs). Format A4 portrait, 794×1123px.

Structure du PDF :
- **En-tête** : logo LaFacette + nom utilisateur + date
- **Direction choisie** : titre, description, rôles liés
- **Profil 6 facettes** : tableau (facette / mots-clés détectés)
- **Comment utiliser ce plan** (encart jaune)
- **Brief de recherche complet** (à coller dans Claude/GPT/Perplexity)
- **Plan 30/60/90 jours** : 3 sections vides à compléter avec lignes pointillées
- **Footer** : "Généré par LaFacette · Méthode ikigai de Marine Perrin" + lien Calendly

Nom du fichier généré : `lafacette-plan-{prenom}-{id-direction}.pdf`

---

## 11. Stack du prototype

- **HTML/CSS/JS vanilla** dans un seul fichier (`ikigai-app.html`, ~137 Ko)
- **localStorage** pour persistance des réponses (clé `lafacette-ikigai-v3`)
- **Web Speech API** (Chrome/Edge/Safari) pour la transcription voice → texte
- **html2pdf.js** via CDN pour la génération PDF
- **Google Fonts** : Sansita, Sansita Swashed, Saira
- Aucun framework, aucun backend
- Trilingue FR/EN/ES (objet `I18N` côté JS)

---

## 12. Ce qui est déjà fait dans le prototype

✅ Branding LaFacette intégral (logo recréé, palette, typo, ton)
✅ 6 facettes / 50 questions / 3 langues
✅ Mode texte ET voice note avec transcription auto par langue
✅ Reprise de session (localStorage)
✅ Formulaire prénom/nom/email/géo/consentement
✅ Validation email
✅ Page résultats : diagramme, blocs par facette avec keywords, 4 intersections
✅ 5 directions cliquables avec modale dédiée
✅ Brief de recherche personnalisé avec social listening obligatoire
✅ Génération PDF du plan d'action côté navigateur
✅ Export JSON, impression, recommencer
✅ CTA Calendly + footer LaFacette complet
✅ Responsive mobile

---

## 13. Ce qui reste à faire pour passer en prod

### Indispensables
- [ ] **Backend léger** pour persister les leads (Supabase / Firebase / Pocketbase / Airtable)
- [ ] **Connecter le formulaire** à l'outil email :
  - Brevo / Mailchimp / Mailerlite / ConvertKit : déclencher l'inscription à « En Voz Alta » si consentement coché
  - Envoyer un email récap des résultats à la personne (template HTML)
  - Notifier Marine (slack/email) qu'un nouveau lead a complété le questionnaire
- [ ] **Hébergement** sur sous-domaine `ikigai.marineperrinislafacette.com`
- [ ] **Vrai logo LaFacette** (SVG officiel à la place du SVG recréé)
- [ ] **RGPD** : page de politique de confidentialité dédiée, mention cookies/localStorage explicite, bouton de suppression de données

### Améliorations UX
- [ ] **Sauvegarde côté serveur** : si l'utilisateur change d'appareil, retrouver sa progression via son email
- [ ] **Reprise par lien magique** : envoyer un email avec lien pour reprendre la session
- [ ] **Voice note → audio stocké** (et pas seulement la transcription) — Marine pourra ré-écouter pour vérifier
- [ ] **Génération automatique du brief APPROFONDI** côté serveur via l'API Claude (Anthropic), au lieu du copier-coller manuel. Ainsi l'utilisateur reçoit directement l'étude marché complète dans son email.
- [ ] **PDF de meilleure qualité** : remplacer html2pdf par un service côté serveur (Puppeteer ou react-pdf) qui produit un PDF identique à ce que Marine designerait dans Canva
- [ ] **Galerie de PDF de la communauté** (avec consentement) : exemples concrets, social proof
- [ ] **Suivi de progression dans le temps** : refaire le questionnaire 6 mois plus tard et comparer

### Monétisation (à discuter avec Marine)
- [ ] **Version gratuite** : questionnaire + résultats sommaires
- [ ] **Version payante** : étude marché complète générée par l'IA + PDF designé pro + appel découverte gratuit inclus
- [ ] Stripe pour le paiement
- [ ] Code promo pour les clients existants LaFacette

### Intégrations recommandées
- [ ] **Calendly** : déjà branché dans les CTA
- [ ] **Brevo / Mailerlite** pour newsletter
- [ ] **Make / Zapier** pour automatiser les flux
- [ ] **Notion ou Airtable** comme back-office pour Marine de voir tous les leads + leurs résultats
- [ ] **Google Analytics / Plausible** pour mesurer conversion par étape (drop-off entre Q1 et Q50)
- [ ] **Tally / Typeform** comme fallback formulaire (mais c'est moins joli que ce qu'on a)

---

## 14. Stack recommandé pour la production

**Option simple (recommandée pour MVP rapide)**
- **Next.js 14+** (App Router) sur Vercel
- **Supabase** pour DB + auth + storage des audios
- **Tailwind CSS** (le design est déjà en variables CSS, traduction facile)
- **Anthropic Claude API** pour générer l'étude marché approfondie côté serveur
- **Resend** ou **Brevo API** pour envoyer les emails
- **Stripe** pour la monétisation
- **react-pdf** côté serveur pour générer des PDFs propres

**Option no-code/low-code**
- **Framer** (Marine connaît déjà : son site actuel est en Framer)
- **Make.com** pour orchestrer le formulaire → Brevo → Anthropic → email
- Inconvénient : génération PDF côté client moins flexible

**Option full-custom**
- **SvelteKit** ou **Astro** pour la rapidité
- Reste identique côté backend/services

---

## 15. Architecture technique cible

```
Frontend (Next.js)
  ├── /                       → Homepage marketing
  ├── /ikigai                 → Le questionnaire (port du prototype)
  ├── /results/[sessionId]    → Page résultats persistée (partageable)
  ├── /dashboard              → Pour Marine : tous les leads + analytics
  └── /api/
       ├── /session/create
       ├── /session/save-answers
       ├── /session/submit         → trigger emails + analyse
       ├── /research/generate      → appel Claude API avec le brief
       ├── /pdf/generate           → render PDF côté serveur
       └── /webhook/calendly       → suivre les RDV pris

Services externes
  ├── Supabase   → DB users + sessions + audio storage
  ├── Anthropic  → génération étude marché
  ├── Brevo      → emails transactionnels + newsletter
  ├── Stripe     → paiements
  └── Calendly   → RDV
```

---

## 16. Variables d'environnement à prévoir

```
ANTHROPIC_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=
BREVO_API_KEY=
BREVO_LIST_ID_EN_VOZ_ALTA=
STRIPE_SECRET_KEY=
STRIPE_PUBLIC_KEY=
RESEND_API_KEY=         # ou Brevo seul
CALENDLY_WEBHOOK_SECRET=
NEXT_PUBLIC_APP_URL=https://ikigai.marineperrinislafacette.com
```

---

## 17. Questions ouvertes à trancher avec Marine

1. **Géographie de la question** : actuellement champ libre + chips. Garde-t-on simple ou on ajoute langues parlées + secteur actuel ?
2. **Gratuit vs payant** : le PDF généré est-il gratuit pour tout le monde, ou réservé aux clients qui paient ?
3. **L'étude marché approfondie côté serveur** (génération par Claude) : on l'inclut dans le gratuit ou c'est l'offre payante ?
4. **Newsletter** : double opt-in ou simple opt-in ?
5. **RGPD** : on garde les données combien de temps ? Politique de suppression auto au bout d'X mois sans activité ?
6. **Comparaison dans le temps** : on permet à l'utilisateur de refaire le questionnaire pour comparer son évolution ?
7. **Partage social** : on génère une carte « Mon ikigai by LaFacette » partageable sur LinkedIn/Insta ?
8. **Multi-utilisateur ou single seat** : Marine seule, ou les coachs partenaires LaFacette peuvent aussi avoir leur version brandée ?

---

## 18. Fichiers de référence

- `ikigai-app.html` — le prototype complet, à porter en composants
- `Marine 2025 (Copy) (45).pdf` — brand book LaFacette (palette, fonts, personas, positionnement, narrative)
- `Design Your Personal Brand.pdf` — méthode programme 1
- `Programa Híbrido Activa tu marca.pdf` — méthode programme 2
- Site live : https://marineperrinislafacette.com

---

## 19. Lien Calendly (utilisé dans les CTA)

```
https://calendly.com/marine-nperrin/30min?hide_landing_page_details=1&hide_gdpr_banner=1
```

---

## 20. Pour démarrer rapidement avec Claude Code

Prompt suggéré à donner à Claude Code en ouverture :

> J'ai un prototype HTML d'une web app (`ikigai-app.html`) et un document de spec (`SPEC-LAFACETTE-IKIGAI.md`).
> Je veux porter ce prototype en application Next.js 14 (App Router) déployable sur Vercel, avec Supabase pour la persistance, l'API Claude d'Anthropic pour générer l'étude marché approfondie, et Brevo pour les emails.
> Commence par : (1) lire les deux fichiers en entier, (2) me proposer une arborescence de fichiers, (3) créer le projet, (4) porter le questionnaire et le formulaire en premier.

Bonne migration ! ✨
