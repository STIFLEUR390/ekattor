# Ekattor 8 → Cameroun : améliorations et éléments à retirer

Objectif : faire correspondre Ekattor 8 (maternelle, primaire, secondaire, supérieur, formation professionnelle) au système éducatif camerounais, sans refonte inutile.

Le logiciel est un ERP scolaire générique (modèle bangladais/anglo-saxon) : la structure académique, la notation, les frais et les rôles ne collent pas. Ce document liste ce qui est **compatible tel quel**, ce qu'il faut **retirer**, ce qu'il faut **ajouter**, puis propose un **plan de migration**.

Sources principales utilisées (vérifiées en décembre 2026) : loi n°98/004 du 14 avril 1998, arrêté conjoint MINEDUB/MINESEC portant calendrier 2026-2027, arrêté MINESEC du 17 mars 2022 (séries et coefficients), décret n°95/035 (probatoire), décret n°2001/041 (organisation des établissements), textes MINESUP sur le LMD, référentiels MINEFOP, circulaires sur les frais exigibles et l'APEE, CamerAttitude (frais et paiements, 27 octobre 2026). Liste complète en fin de document.

---

## 1. Ce qui est déjà bon (à garder)

| Module | Pourquoi ça tient |
|---|---|
| Auth + rôles + permissions | Couvre admin, enseignant, élève, parent, comptable, bibliothécaire ; il suffit d'ajouter les rôles camerounais. |
| Multi-établissements | Utile pour un groupe scolaire (maternel + primaire + secondaire + CFP). |
| Classes / sections / matières / emplois du temps | Modèle générique réutilisable, à enrichir (cycle, série, sous-système). |
| Notes + gradebook | Base correcte, mais la pondération et le bulletin sont à refaire. |
| Présences | Conforme à la pratique (appel par séquence/cours). |
| Frais, factures, paiements, dépenses | Bon socle, à adapter aux frais officiels et au Mobile Money. |
| Bibliothèque, noticeboard, événements, messagerie | Utiles et sans conflit culturel. |
| API Sanctum | Réutilisable pour une app mobile parent/élève. |
| PDF (dompdf) | Suffisant pour bulletins, reçus, attestations. |

---

## 2. Ce qu'il faut retirer ou désactiver

### 2.1 Paiements inadaptés

| À retirer | Remplacer par |
|---|---|
| Stripe, PayPal, Razorpay, Paytm, Flutterwave, Paystack | MTN MoMo, Orange Money, Campost, Express Union, Afriland First Bank (canaux officiels des frais exigibles depuis 2024) |
| Devise USD par défaut (`global_settings.system_currency`) | XAF (FCFA), format `1 234 567 FCFA`, sans décimales |
| Paiement en ligne sans matricule | Paiement rattaché au **matricule unique** (cartescolaire.cm) + reçu numéroté |

Depuis la rentrée 2024, les frais exigibles du secondaire public passent **uniquement** par voie électronique (Campost, Express Union, MTN, Orange, Afriland). Un module « paiement en espèces à la caisse » reste nécessaire pour le privé, les frais d'APEE et les frais d'examen, mais il doit être tracé séparément.

### 2.2 Modèle SaaS inutile si l'installation est mono-école

À désactiver pour un déploiement d'établissement : `packages`, `subscriptions`, paiement d'abonnement, pages « pricing », addons payants (transport, online courses, live class, HR, inventory, alumni, sms_center, assignments, payment_gateways). Ces modules sont vides ou quasi vides dans le code livré et n'ont pas de sens au Cameroun.

À garder uniquement si le produit est revendu à plusieurs écoles : le multi-tenant, mais alors il faut un vrai isolement des données et une facturation en FCFA.

### 2.3 Résidus du modèle d'origine

- Langue par défaut `english` + `Bangla` uniquement → ajouter `fr` et `en`, supprimer `Bangla`.
- Timezone `Asia/Dhaka` → `Africa/Douala` (UTC+1).
- Données de démo (écoles, élèves, paiements) → vider avant mise en production.
- Branding « Ekattor », « Creativeitem », textes du site vitrine → remplacer.
- Vérification du code d'achat Envato (`InstallController`) → supprimer : la version installée est « nulled », cette vérification est de toute façon contournée (`session(['purchase_code_verified' => 1])`). Utiliser une copie licenciée.
- `minimum-stability: dev` et dépendances non épinglées → à corriger, pas à retirer.

### 2.4 Conceptions académiques étrangères

- **GPA / grade points** : absents du système camerounais (sauf supérieur avec MGP /4). À ne pas exposer aux parents du primaire/secondaire.
- **« Sections » A/B/C** au sens bangladais : au Cameroun « section » = secteur francophone/anglophone ou série. Renommer et réaffecter.
- **Matières optionnelles libres** : au secondaire, les matières et coefficients sont fixés par la série ; il faut un référentiel, pas une saisie libre.
- **« Admit card »** (convocation d'examen générique) → à transformer en carte d'élève avec matricule/QR et en convocation aux examens officiels (numéro de table, centre d'examen).

---

## 3. Structure réelle à modéliser

### 3.1 Trois ordres, cinq types d'établissement

| Ordre | Ministère | Établissements | Durée |
|---|---|---|---|
| Enseignement de base | MINEDUB | Maternelle | 2 ans (petite, moyenne, grande section) ; âge d'entrée 4 ans |
| Enseignement de base | MINEDUB | Primaire | 6 ans (SIL→CM2 / Class 1→6) |
| Enseignement secondaire | MINESEC | Collège, lycée général, lycée technique, section artisanale | 4 + 3 ans (FR) / 5 + 2 ans (EN) |
| Enseignement supérieur | MINESUP | Universités d'État, universités privées, IPES, grandes écoles | LMD : 3 + 2 + 3 ans |
| Formation professionnelle | MINEFOP | Centres publics et privés agréés | variable (CQP, attestation) |

La loi n°98/004 du 14 avril 1998 (article 17) fixe ces trois ordres ; un établissement appartient donc à **un** ministère de tutelle, ce qui doit devenir un champ obligatoire.

### 3.2 Niveaux et examens

**Maternelle (MINEDUB)**
- Francophone : petite section, moyenne section, grande section.
- Anglophone : pre-nursery, nursery 1, nursery 2.
- Pas d'examen national ; pas de bulletin noté au sens strict (observation, domaines de développement). Le bulletin chiffré /20 est un abus : prévoir un bulletin d'observation.

**Primaire (MINEDUB)**
- Francophone : SIL, CP, CE1, CE2, CM1, CM2.
- Anglophone : Class 1 à Class 6.
- Fin de cycle : **CEP** (francophone), **FSLC** (anglophone), **Common Entrance** pour l'entrée en Form 1 / concours d'entrée en 6e.
- Promotion annuelle par moyenne, avec redoublement possible.

**Secondaire général (MINESEC)**
- Francophone : 6e, 5e, 4e, 3e → **BEPC** ; 2nde, 1ère → **Probatoire**, Terminale → **Baccalauréat** (OBC).
- Anglophone : Form 1→5 → **GCE O/L** ; Lower Sixth + Upper Sixth → **GCE A/L** (GCE Board).
- Séries du bac (arrêté du 17 mars 2022) : A1, A2, A3, A4, A5, ABI (littéraires) ; C, D, E (scientifiques) ; TI (technologies de l'information) ; SH (sciences humaines, probatoire) ; AC (arts cinématographiques).
- Coefficients officiels par série (ex. Terminale C : Maths 7, Physique 4, Chimie 2, SVTEEHB 2, Informatique 4 ; Terminale D : Maths 4, Physique 3, Chimie 2, SVTEEHB 6, Informatique 2). Les matières sont réparties en **1er groupe** (écrits éliminatoires) et **2e groupe**.

**Secondaire technique (MINESEC)**
- 1er cycle (1re à 4e année) → **CAP**.
- 2nd cycle : seconde, première (Probatoire), Terminale → **BT**, **BP** ou **Bac F**.

**Supérieur (MINESUP, LMD)**
- Licence 6 semestres / 180 crédits ; Master 4 semestres / 120 crédits ; Doctorat 6 semestres / 180 crédits.
- UE de 1 à 6 crédits, 30 crédits par semestre (24 à 36 tolérés).
- Note de Licence : CC 30 % + EF 70 %, ou CC 20 % + TPE 20 % + EF 60 % ; validation à 50/100 ; MGP ≥ 2/4 pour progresser.
- Documents : relevé de notes + crédits, diplôme, supplément au diplôme.

**Formation professionnelle (MINEFOP)**
- Centres publics et **centres privés agréés**.
- Certifications : **CQP** (Certificat de Qualification Professionnelle), attestation de fin de formation ; référentiels homologués MINEFOP.
- Apprentissage / formation duale, FNE, ONEFOP.

### 3.3 Calendrier officiel (2026-2027)

| Élément | Valeur |
|---|---|
| Rentrée | lundi 7 septembre 2026, 7h30 |
| Fin d'année | vendredi 30 juillet 2027, 15h30 |
| Trimestres | 3 |
| Séquences | 6 (2 par trimestre, pratique courante) |
| Vacances de Noël | 18 décembre 2026 15h30 → 4 janvier 2027 7h30 |
| Vacances de Pâques | 25 mars 2027 15h30 → 12 avril 2027 7h30 |
| Examens blancs | 14-17 avril 2027 |
| Examens officiels secondaire | 19 avril → 30 juillet 2027 |
| Examens officiels éducation de base | 10 mai → 30 juillet 2027 |
| Horaire | 32 h 15/semaine en continu, 26 h/semaine en double vacation |
| Volume primaire | 1 161 h/an (840 h systématique + 240 h intégration/évaluation + 81 h récréation) |
| Volume maternelle | 720 h/an (30 h/semaine) |

Le calendrier doit être **paramétrable par année scolaire** (dates, séquences, vacances, examens) et non codé en dur.

---

## 4. Évaluation : le cœur du problème

Ekattor note par « examens » ponctuels avec un barème (`grade_settings`), sans trimestre, sans séquence, sans coefficient par classe, sans rang ni décision de passage. C'est le point le plus éloigné du Cameroun.

### 4.1 Modèle camerounais à implémenter

1. **Séquence** : unité d'évaluation (2 par trimestre, 6 par an). Chaque séquence porte des notes par matière.
2. **Trimestre** : agrège les séquences (moyenne des séquences ou pondération paramétrable) + éventuellement une composition de fin de trimestre.
3. **Matière** : note /20, **coefficient dépendant de la série et du niveau**.
4. **Moyenne** : Σ(note × coefficient) / Σ(coefficients), arrondie à 2 décimales.
5. **Bulletin** : par matière — notes de séquence, moyenne, coefficient, total, rang de la matière ; en pied — moyenne générale, moyenne de classe, min/max, rang, absences, note de discipline, appréciation du conseil de classe, décision (admis / redouble / ajourné), visa du chef d'établissement.
6. **Conseil de classe** : saisie des appréciations, décision de passage, tableau d'honneur (seuil paramétrable, souvent ≥ 14/20), félicitations, avertissements.
7. **Mentions** au bac : passable < 12, assez bien 12-14, bien 14-16, très bien ≥ 16.
8. **GCE** : notation par lettre A-E/U par matière (pas de /20), O/L ≥ 6 matières dont English, French, Mathematics ; A/L ≤ 5 matières avec O/L et 4 matières réussies.
9. **Supérieur** : notes /20 ou /100, crédits par UE, moyenne pondérée par crédits, MGP /4, compensation et capitalisation, session normale/rattrapage.

### 4.2 Ce qu'il faut ajouter en base

```
academic_years (start, end, official_calendar_ref)
terms (academic_year_id, number 1-3, start, end)
sequences (term_id, number 1-6, start, end, type: normal|composition)
class_levels (cycle, level, subsystem, official_name)
series (code A1..E, TI, SH, AC, filière technique, diplôme visé)
subjects (code, name_fr, name_en, category: general|technique|transversal)
subject_coefficients (series_id, class_level_id, subject_id, coefficient, group 1|2)
evaluations (sequence_id, subject_id, class_id, type: devoir|interro|composition|EF|CC|TPE, max_score)
marks (evaluation_id, student_id, score, absent, justified)
report_cards (student_id, term_id, average, rank, class_average, min, max, decision, appreciation, discipline_mark)
report_card_lines (report_card_id, subject_id, sequence_marks, average, coefficient, total, rank)
class_councils (class_id, term_id, date, president, decisions json)
```

### 4.3 Règles métier à coder

- Blocage de la saisie d'une note > 20 ou < 0, et des absences justifiées/non justifiées.
- Verrouillage d'une séquence après validation par le chef d'établissement (workflow : saisie enseignant → contrôle censeur → publication).
- Recalcul automatique des moyennes et rangs à chaque validation.
- Bulletin bilingue FR/EN généré en un clic, avec en-tête officiel (République du Cameroun, ministère, devise « Paix – Travail – Patrie », établissement, année scolaire).
- Historique : un bulletin publié ne se modifie plus ; correction par avenant tracé.

---

## 5. Frais scolaires et paiements

### 5.1 Référentiel officiel à intégrer

| Niveau | Frais exigibles (public) | APEE | Examens |
|---|---|---|---|
| Primaire | 0 FCFA (gratuité depuis 2000) | 5 000-15 000 FCFA | CEP/FSLC/Common Entrance : 6 000 FCFA |
| Secondaire 1er cycle général | 7 500 FCFA | ≤ 25 000 FCFA | BEPC : 6 000 FCFA (à confirmer) |
| Secondaire 2nd cycle général | 10 000 FCFA | ≤ 25 000 FCFA | Probatoire/Bac : 12 000 FCFA |
| Secondaire 1er cycle technique | 10 000 FCFA | ≤ 25 000 FCFA | CAP : 6 000 FCFA (à confirmer) |
| Secondaire 2nd cycle technique | 15 000 FCFA | ≤ 25 000 FCFA | BT/BP/Bac F : 12 000 FCFA |
| Maternelle publique | ~30 000 FCFA (documents, tabliers) | variable | — |

Le privé fixe ses frais librement (souvent 150 000-500 000 FCFA/an au secondaire, davantage en université privée) : le paramétrage doit être **par établissement et par niveau**, avec tranches.

### 5.2 À ajouter

- Structure de frais par cycle/série : inscription, scolarité, APEE, examen, assurance, visite médicale, tenue, transport, cantine.
- Paiement en **tranches** (souvent 3 : rentrée, janvier, avril) avec échéances et pénalités paramétrables.
- **Matricule unique** comme clé de paiement ; rapprochement automatique des paiements électroniques (Campost, Express Union, MTN, Orange, Afriland) par import de fichier ou API.
- Reçu numéroté séquentiel, non modifiable, avec QR de vérification.
- Gestion des **cas sociaux** (exonérations, bourses, échelonnement) validée par le chef d'établissement.
- Relances SMS/WhatsApp aux parents (MTN/Orange), pas Twilio par défaut.
- Caisse/économat : journal de caisse, clôture quotidienne, rapport pour l'intendant.

---

## 6. Rôles et organigramme

Remplacer les rôles génériques par les fonctions réelles (décret n°2001/041) :

| Rôle | Portée |
|---|---|
| Proviseur (lycée) / Directeur (collège, primaire, maternelle) | Direction, budget, décisions, visa des bulletins |
| Censeur (lycée uniquement) | Pédagogie, discipline, emplois du temps, contrôle des notes |
| Chef des travaux (lycée technique) | Ateliers, plateaux techniques |
| Surveillant général | Absences, discipline, sectorisation |
| Intendant (lycée) / Économe (collège) | Finances, comptabilité matières, inventaire |
| Chef de département / chef de matière | Coordination pédagogique, harmonisation des notes |
| Enseignant | Notes, présences, syllabus, appréciations |
| Élève | Consultation notes, emploi du temps, frais |
| Parent / tuteur | Suivi de l'enfant, paiements, absences |
| APEE | Consultation (lecture seule sur les finances de l'APEE) |
| Inspecteur / délégué régional ou départemental | Contrôle, statistiques, rapports |

Cas bilingue : un établissement peut avoir deux adjoints (secteur francophone, secteur anglophone), donc **deux sections linguistiques** dans la même école, avec classes et bulletins séparés.

---

## 7. Multilinguisme et localisation

- Interface FR par défaut, EN en second ; traduction des libellés via la table `language` (déjà là) mais **français en premier**.
- Noms officiels bilingues : « République du Cameroun / Republic of Cameroon », « Ministère de l'Éducation de Base / Ministry of Basic Education », etc.
- Bulletins, reçus, attestations et convocations générés en FR et EN.
- Formats : date `jj/mm/aaaa`, monnaie `XAF`, séparateur d'espace, pas de décimales sur les montants.
- Téléphone comme identifiant parent (l'e-mail est souvent absent) + OTP SMS.

---

## 8. Examens nationaux et concours

Ekattor gère des « examens » internes. Il faut un module séparé :

- **Sessions d'examen** : BEPC, Probatoire, Bac, CAP, BT/BP, GCE O/L, GCE A/L, CEP, FSLC, Common Entrance.
- **Inscription** : numéro de table, centre d'examen, série, frais d'examen (6 000 ou 12 000 FCFA), pièces justificatives.
- **Résultats** : import des listes officielles, taux de réussite par classe/série/matière, mentions.
- **Concours** : entrée en 6e, ENAM, ENS, ENSP, INJS, etc. — dates, épreuves, admissibilité, listes.
- **Examens blancs** : même moteur que les examens internes, avec PV de délibération.

---

## 9. Supérieur et formation professionnelle

Ces deux cas ne sont pas couverts par le modèle « classe + bulletin ».

**Supérieur**
- Filière → parcours → semestre → UE → EC.
- Crédits, capitalisation, compensation, MGP, session de rattrapage.
- Relevé de notes semestriel, supplément au diplôme.
- Pas de « classe » ni de « rang » : moyenne par UE et par semestre.

**Formation professionnelle**
- Centre, filière, référentiel de certification, durée en heures.
- Apprenants (pas « élèves »), formateurs, ateliers.
- Évaluation par compétences (acquis/non acquis), attestation, CQP.
- Financement : FNE, entreprises, apprentissage dual.

---

## 10. Sécurité, conformité, exploitation

- Retirer `.env` du dépôt et changer `APP_KEY` (la clé actuelle est publique dans l'historique Git).
- Supprimer le contournement du code d'achat et les appels `env()` hors config.
- Journal d'audit (qui a modifié une note, un paiement, un bulletin) — exigence de base pour un établissement.
- Sauvegardes quotidiennes + export annuel des bulletins (obligation de conservation des archives scolaires).
- Fonctionnement en bande passante faible : pages légères, PWA/mode hors ligne pour la saisie des notes, pas de dépendance CDN.
- Protection des données des mineurs : accès parent limité à ses enfants, consentement, purge après départ.
- Tests : au minimum des tests Pest/PHPUnit sur les calculs de moyenne, de rang, de frais et les décisions de passage (aujourd'hui zéro test).

---

## 11. Plan de migration proposé

| Phase | Contenu | Effort indicatif |
|---|---|---|
| 0. Nettoyage | Retirer addons/passerelles inutiles, `.env`, branding, données démo ; passer en FR/XAF/Africa-Douala | 2-3 j |
| 1. Structure | cycles, niveaux, séries, sous-systèmes, ministères, matricule, année scolaire + trimestres + séquences | 1-2 sem. |
| 2. Évaluation | notes par séquence, coefficients par série, moyennes, rangs, bulletins FR/EN, conseils de classe, décisions | 2-3 sem. |
| 3. Frais | référentiel officiel, tranches, APEE, examens, cas sociaux, reçus, Mobile Money + rapprochement | 2-3 sem. |
| 4. Examens | sessions nationales, centres, numéros de table, résultats, concours | 1-2 sem. |
| 5. Supérieur/CFP | UE/crédits/MGP, ou référentiel de compétences CQP | 2-3 sem. |
| 6. Conformité | audit log, sauvegardes, tests, documentation, formation des utilisateurs | 1-2 sem. |

Ordre de priorité si le budget est limité : **phase 1 + 2** (sans bulletins conformes, le logiciel est inutilisable au Cameroun), puis **phase 3** (les frais sont contrôlés), le reste ensuite.

---

## 12. Pièges à éviter

- Ne pas plaquer le modèle français (trimestres + moyennes /20) sur le supérieur : le LMD fonctionne en semestres et crédits.
- Ne pas oublier le sous-système anglophone : GCE O/L et A/L ne se notent pas sur 20.
- Ne pas coder les frais en dur : les montants changent par arrêté (frais d'examen passés de 3 500 à 6 000 FCFA en 2023, de 9 500 à 12 000 en 2024).
- Ne pas confondre « section » (francophone/anglophone ou série) et « salle ».
- Le probatoire est obligatoire pour le bac (décret n°95/035) : une seule série par an, pas de candidat libre au bac sans probatoire.
- Les établissements privés ne suivent pas les mêmes frais : prévoir un paramétrage distinct, jamais un barème national unique.
- Le calendrier officiel change chaque année : ne jamais le hardcoder.

---

## Sources

- Loi n°98/004 du 14 avril 1998 d'orientation de l'éducation — https://www.prc.cm/fr/actualites/lois-et-reglements/282-loi-n-98-004-du-14-avril-1998-d-orientation-de-l-education
- Wikipédia, « Système éducatif au Cameroun » — https://fr.wikipedia.org/wiki/Syst%C3%A8me_%C3%A9ducatif_au_Cameroun
- MINEDUB / MINESEC, arrêté conjoint portant calendrier scolaire 2026-2027 (via https://www.sikafinance.com/fr/press/57230-calendrier-scolaire-2026-2027-officiel)
- MINESEC, arrêté du 17 mars 2022 (séries et coefficients du baccalauréat) — via https://www.cameroon-tribune.cm/article.html/55538/fr.html/baccalaureat-2026-les-series-et-coefficients
- Décret n°95/035 du 24 février 1995 (probatoire obligatoire) — via https://www.cameroon-tribune.cm/article.html/46052/fr.html/baccalaureat-2025-le-probatoire-reste-obligatoire
- Décret n°2001/041 du 19 février 2001 (organisation des établissements scolaires) — https://www.prc.cm/fr/actualites/lois-et-reglements/56-decret-n-2001-041-du-19-fevrier-2001
- MINESUP / Université de Yaoundé I, « Guide LMD » — https://www.uy1.uninet.cm/wp-content/uploads/2024/04/GUIDE-LMD-2.pdf
- MINEFOP — https://minefop.cm/fr/
- CamerAttitude, « Frais scolaires au Cameroun » — https://camerattitude.com/frais-scolaire-cameroun/
- SuGes, « Notes et moyennes au Cameroun » — https://suges.cm/blog/notes-moyennes-cameroun
- Cameroon GCE Board — https://camgceb.org/
- Office du Baccalauréat du Cameroun — https://obc.cm/
