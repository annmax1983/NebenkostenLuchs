# NebenkostenLuchs — Vérifier son décompte de charges

**Vérifiez votre décompte de charges allemand en quelques minutes, lettre de contestation incluse.**

[English](../README.md) | [中文](README_zh.md) | [Deutsch](README_de.md) | [Español](README_es.md) | [日本語](README_ja.md) | Français

NebenkostenLuchs est une extension Chrome / Edge (Manifest V3) qui vérifie votre décompte de charges allemand (Nebenkostenabrechnung) directement dans le navigateur : 31 contrôles avec références légales, quotes-parts recalculées en direct, délai de contestation compté depuis la réception du décompte, comparaison avec la moyenne du DMB et avec l’année précédente, et une lettre de contestation modifiable en PDF. Les logements, décomptes, courriers et rapports restent sur votre appareil. Sans compte, sans envoi, sans télémétrie.

## Ce qu’elle fait

- **Vérification en trois étapes** : en-tête du décompte, lignes de charges, chauffage et CO₂. Votre part et le résultat sont recalculés en direct ; l’import PDF (Pro) peut préremplir l’en-tête et les lignes de charges à partir d’un décompte PDF texte.
- **En-tête** : logement, période de décompte, jour de réception du décompte, surface du logement et surface du bâtiment, acomptes imputés (ou acompte mensuel), solde à payer ou à rembourser, coût total indiqué, date du décompte et une note.
- **Lignes de charges** : une ligne par poste du décompte : type de charge du catalogue BetrKV (ou reconnu d’après le libellé), libellé d’origine, coût total, clé de répartition (surface, consommation, personnes, unités, autre, non indiquée), votre part et si la charge est prévue dans votre bail.
- **Chauffage et eau chaude** : lignes séparées ou regroupées, part consommation indiquée sur le décompte, si le chauffage a été facturé à la consommation, si l’information mensuelle de consommation est arrivée et si les compteurs sont relevables à distance.
- **CO₂** : énergie de chauffage, émissions du bâtiment (kg CO₂/m²/an), coût total du CO₂ et part du bailleur indiquée sur le décompte.

## Les 31 contrôles

Chaque résultat indique la règle et la référence légale, explique ce qu’il signifie et ce que vous pouvez faire.

- **Formels et arithmétiques (F01–F09)** : période de plus ou moins 12 mois, décompte reçu après le délai de 12 mois du § 556 Abs. 3 BGB, acomptes ne correspondant pas au montant mensuel, somme des lignes différente du total indiqué, quote-part de surface mal calculée, résultat qui ne découle pas de ses propres chiffres, informations manquantes, date de réception absente ou seulement approximative.
- **Types de charges (K01–K07)** : charges non répercutables comme la gestion, l’entretien, les frais bancaires et les loyers impayés (§ 1 Abs. 2 BetrKV), « autres charges d’exploitation » non couvertes par votre bail (§ 2 Nr. 17 BetrKV), types de charges non reconnus, redevance câble/haut débit pour les jours après le 30 juin 2024 (§ 2 Nr. 15 BetrKV), ligne de gardien contenant des travaux de réparation, même poste compté deux fois, aucune ligne de chauffage trouvée.
- **Répartition (V01–V04)** : charges mesurables réparties uniquement par surface (§ 556a Abs. 1 BGB), surface du bâtiment modifiée de plus de 10 % par rapport à l’année précédente, surface du logement différente de celle du bail, clé de répartition modifiée depuis l’an dernier.
- **Chauffage (H01–H04)** : part consommation hors de la plage 50–70 % du § 7 Abs. 1 HeizkostenV, chauffage non facturé à la consommation (réduction de 15 % du § 12 Abs. 1 HeizkostenV), absence d’information mensuelle de consommation (réduction de 3 %), compteurs non relevables à distance (réduction de 3 % pour les périodes allant jusqu’en 2027).
- **CO₂ (C01–C03)** : répartition du CO₂ de votre bâtiment selon la CO2KostAufG, part du bailleur trop faible ou répartition invérifiable faute de valeur d’émission.
- **Moyenne et année précédente (B01–B04, Pro)** : un type de charge ou le total au-dessus de la moyenne nationale du Betriebskostenspiegel du DMB, variations de coûts par rapport à l’an dernier ou absence du décompte précédent pour comparer.

## Résultats et montants

- **Montants fermes** : sommes trop facturées ou qui ne sont plus dues (par exemple une charge non répercutable, la redevance câble après le 30 juin 2024, une quote-part de surface mal calculée ou une part de CO₂ du bailleur trop faible).
- **Réductions possibles (estimation)** : réductions en pourcentage de la HeizkostenV, signalées comme estimations et non comme promesses.
- **Notes** : expliquent la répartition du CO₂ et d’autres éléments sans réclamer d’argent.
- Chaque résultat dit **ce qu’il signifie** et **ce que vous pouvez faire**. Les résultats signalés comme anomalie avec un montant sont cochés par défaut pour la lettre ; les autres résultats utilisables se cochent un par un et les notes internes restent hors de la lettre.
- **Comment les chiffres ont été calculés** : les formules de la quote-part de surface, des acomptes et du résultat sont affichées sous les résultats.

## Délai de contestation

- Compté à partir du jour de réception du décompte : 12 mois (§ 556 Abs. 3 BGB), en tenant compte des jours fériés du Land choisi.
- L’aperçu affiche un compte à rebours par décompte et distingue expiré, échéance aujourd’hui, provisoire (date de réception approximative) et date de réception manquante.
- **Rappels du navigateur 30, 7 et 1 jour avant l’échéance** (vérification locale quotidienne, sans réseau). Pro exporte en plus l’échéance en fichier calendrier (`.ics`) avec rappel.
- Les décomptes passent par **Brouillon → Vérifié → Contestation enregistrée → Traité** ; une note peut être ajoutée au moment de clore.

## Documents

Les trois documents sont générés en local avec pdf-lib, en allemand formel, sans marque, et modifiables dans l’aperçu avant l’export.

- **Lettre de contestation (PDF)** : reprend les résultats sélectionnés en demandant de supprimer, corriger ou expliquer chaque poste, avec vos coordonnées, l’adresse du bailleur et un délai de correction (14 jours par défaut). En cas de solde à payer, un paragraphe de **paiement sous réserve (unter Vorbehalt)** est inclus par défaut et peut être désactivé ; la demande de consultation des justificatifs (Belegeinsicht) peut être ajoutée. L’export fait passer le décompte à « Contestation enregistrée ».
- **Demande de consultation des justificatifs (Belegeinsicht, PDF)** : demande les factures originales et les contrats des types de charges sélectionnés.
- **Rapport de contrôle (PDF)** : votre résultat avec tous les constats, leur signification et une action suggérée.

## Moyenne et comparaison annuelle (Pro)

- Coût par m² et par mois face à la moyenne nationale du **Betriebskostenspiegel du DMB 2024** : une moyenne statistique, pas une limite légale.
- Comparaison ligne par ligne avec le décompte de l’année précédente pour le même logement : hausses par m² et par mois, postes nouveaux et postes disparus.
- Pour comparer, ajoutez le décompte de l’année précédente pour le même logement.

## Import PDF (Pro)

- Lit les **décomptes PDF texte** dans l’onglet de l’extension avec pdf.js intégré ; les images scannées sans couche de texte ne sont pas traitées et les chiffres se saisissent à la main.
- Affiche l’en-tête et les lignes trouvés avec un niveau de confiance. **Rien n’est appliqué avant votre confirmation** ; un avertissement signale le remplacement de valeurs existantes.
- La date de réception n’est **pas** déduite du PDF : saisissez le jour où le courrier est arrivé dans votre boîte aux lettres.

## Logements, réglages et données

- **Logements** : nom, adresse, adresse du bailleur/de la gérance, Land, acompte mensuel ; l’historique est regroupé par logement.
- **Réglages** : langue de l’interface (automatique ou l’une des six), rappels d’échéance, Land, vos nom et adresse pour les courriers, logements, gestion des données.
- **Historique** : tous les décomptes par logement avec statut, période et résultat, plus le tableau annuel.
- **Sauvegarde** : exportez toutes les données en JSON et réimportez-les sur un autre appareil ou après une réinstallation ; « Supprimer toutes les données » efface tout sauf votre licence.
- **Six langues d’interface** : anglais (par défaut), allemand, espagnol, français, japonais et chinois. Les lettres et rapports restent en allemand.

## Confidentialité et autorisations

| Autorisation | À quoi elle sert |
|---|---|
| `storage` | Enregistrer en local logements, décomptes, réglages, vos coordonnées pour les courriers, l’état des rappels et de la licence |
| `unlimitedStorage` | Enregistrements locaux plus volumineux de décomptes, lignes de charges et textes enregistrés |
| `alarms` | Vérification locale quotidienne des délais de contestation à venir pour les rappels du navigateur |
| `notifications` | Notification locale du navigateur 30, 7 et 1 jour avant un délai de contestation |
| `https://api.annmax1983.com/*` | Activation et vérification de licence uniquement |

- Aucun script de contenu, aucun accès aux pages consultées, aucune autorisation `tabs`, `scripting` ou `downloads`.
- Aucune analyse, aucune télémétrie, aucun compte. Les fonctions gratuites n’effectuent aucune requête réseau.
- Aucun code distant : tous les scripts, `pdf-lib` et `pdf.js` sont inclus dans le paquet (CSP `script-src 'self'`).

## Gratuit vs Pro

- **Gratuit** : 1 logement et 1 décompte, avec tous les contrôles, références légales, montants, délais, rappels du navigateur et export/import de sauvegarde JSON.
- **Pro** : logements et décomptes illimités, import de PDF texte, comparaison avec la moyenne et l’année précédente, lettre de contestation, demande de consultation des justificatifs et rapport de contrôle en PDF, et export calendrier (`.ics`). Licence unique, sans abonnement.

La licence est vérifiée au plus toutes les deux heures. Sans clé de licence, aucune requête réseau n’est faite ; si le serveur de licences est injoignable, une licence en cache non expirée continue de fonctionner.

## Compilation et tests

```bash
npm install
npm test                  # node --test tests/*.test.mjs
npm run locales           # vérifie les six langues (clés, variables, longueurs)
npm run pages             # régénère index.html et privacy-policy.html depuis tools/templates/
npm run build             # minifie, vérifie et écrit le zip de publish
node tools/shoot.js       # captures pour la boutique et promo.png depuis la vraie page
```

`npm run build` refuse de produire le paquet si les versions diffèrent, si un fichier référencé par le manifeste ou une page manque, s’il manque une clé à une langue ou si une clé `data-i18n` utilisée en HTML/JS n’a pas de message.

## Limites connues

- Les documents (lettre de contestation, demande de consultation des justificatifs, rapport de contrôle) sont en allemand quelle que soit la langue de l’interface.
- L’import PDF ne traite que les PDF texte ; pas d’OCR pour les scans.
- Les réductions en pourcentage (15 % et 3 %) sont des estimations et la comparaison de référence est une moyenne statistique, pas une limite légale.
- Chrome pour ordinateur et Microsoft Edge (Manifest V3, Chrome 116+). Sans lien avec Google ou Microsoft.
- NebenkostenLuchs aide à vérifier un décompte de charges et à préparer des courriers ; il ne s’agit pas d’un conseil juridique et il ne remplace pas l’examen par une association de locataires (Mieterverein) ou un avocat. Consultez votre bail et demandez conseil avant de retenir un paiement.

Plus d’outils et de support : https://annmax1983.com/extensions/nebenkostenluchs
