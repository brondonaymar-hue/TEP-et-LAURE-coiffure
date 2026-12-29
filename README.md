# TEP et LAURE Coiffure — site vitrine (Yaoundé)

Site statique (HTML, CSS, JavaScript). Un **questionnaire en 3 questions** (coiffure homme, coiffure femme ou pose d'ongles) propose le bon numéro WhatsApp :
- **Homme** → +237 6 56 77 35 78
- **Femme** et **pose d'ongles** → +237 6 95 34 79 25

```
docs/                  le site mis en ligne : index.html, style.css, app.js, config.js,
                       robots.txt, sitemap.xml, llms.txt, 404.html, favicon.svg, og.jpg, assets/ (photos)
tools/set-site-url.py  change l'adresse du site dans les fichiers
vercel.json            indique à Vercel de publier le dossier docs/
```

## Mise en ligne sur Vercel
1. Déposez **tout le contenu de ce dossier** à la racine d'un dépôt GitHub (`vercel.json` et `docs/` doivent être visibles dans la liste principale).
2. Sur vercel.com : **Add New → Project** → importez le dépôt → **Deploy**.
3. Si Vercel affiche « 404 : page introuvable » : **Project → Settings → General → Root Directory**, saisissez `docs`, **Save**, puis **Deployments → Redeploy** (décochez « Use existing Build Cache »).

## Mise en ligne sur GitHub Pages
**Settings → Pages** → Deploy from a branch → `main` → dossier **/docs**.

## Changer l'adresse du site
Les fichiers utilisent `https://tep-laure-coiffure.vercel.app`. Si votre adresse est différente :
`python3 tools/set-site-url.py https://VOTRE-ADRESSE`, puis redéposez les fichiers modifiés.

## Changer les numéros ou les questions
Numéros : `docs/config.js` (`whatsapp` pour les hommes, `whatsappFemme` pour les femmes et les ongles) et les liens `wa.me` / `tel:` de `docs/index.html`. Les choix du questionnaire sont dans `docs/app.js`.

## Référencement (SEO) et assistants IA (GEO)
Titre, description, canonique, aperçu de partage (`og.jpg`), données structurées (salon de coiffure et d'onglerie, questions fréquentes), `robots.txt` (moteurs et assistants IA autorisés), `sitemap.xml` et `llms.txt` sont en place. Aucun horaire, tarif ni avis n'est inventé.
À faire en dehors du site : fiche **Google Business Profile**, vrais avis clients, **Google Search Console** (envoyer `sitemap.xml`), annuaires locaux (Maligah, GoAfrica…).

## À compléter
Prestations à confirmer, horaires, tarifs, adresse exacte, noms de l'équipe, coordonnées GPS.
