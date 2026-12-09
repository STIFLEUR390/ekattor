# Ekattor 8 — Inventaire complet des fonctionnalités

Version applicative : `2.3` (clé `version` dans `global_settings`)
Base : Laravel 9, PHP 7.3–8.x, MySQL/MariaDB, Blade + Bootstrap 5 + jQuery.

---

## 1. Plateforme et architecture

- **Multi-écoles (SaaS)** : table `schools`, chaque école a ses utilisateurs, classes, réglages et moyens de paiement.
- **Super Admin global** : crée/édite/active les écoles, gère les forfaits et les abonnements.
- **Panneaux séparés par rôle** (middlewares `superAdmin`, `admin`, `teacher`, `parent`, `student`, `accountant`, `librarian`) + garde `role_id`.
- **Rôles en base** : `superadmin`, `admin`, `teacher`, `accountant`, `librarian`, `parent`, `student`, `user`, `alumni`.
- **Sessions académiques** : création, activation d'une session courante (`running_session`), historique par session.
- **Installateur web** en 5 étapes : vérification des prérequis, code d'achat Envato, connexion BDD, import du schéma (`public/assets/install.sql`, 45 tables), création du super-admin + session de départ.
- **Assistant de mise à jour** (`Updater`) et **gestionnaire d'addons** (upload zip, activation/désactivation).
- **Multi-langue** : table `language` + `get_phrase()`, interface de traduction par clé, langues par défaut anglais et bengali ; langue choisie par utilisateur.
- **Réglages globaux** (`global_settings`) : nom du système, logo clair/sombre/favicon, devise et position, timezone, adresse, téléphone, fax, e-mail, réseaux sociaux, textes du site, mentions de pied de page.
- **API JSON** avec Laravel Sanctum (tokens personnels).

---

## 2. Super Admin

### Écoles
- Liste, création, édition, changement de statut (actif/inactif), liste des administrateurs par école.

### Forfaits et abonnements
- CRUD des forfaits (`packages`) : nom, prix, durée, limites.
- Rapport des abonnements, filtres, abonnements en attente de paiement, abonnements expirés.
- Validation/rejet d'un paiement d'abonnement, suppression.
- Paiement en ligne des abonnements : PayPal, Stripe, Razorpay, Paytm (+ callback Paytm).
- Paiement hors ligne (preuve de virement) avec validation.

### Addons
- Liste des addons, installation par upload ZIP, activation/désactivation, suppression.
- Addons prévus par le code : `transport`, `online_courses`, `online_live_class`, `hr_management`, `inventory_manager`, `alumni_manager`, `sms_center`, `assignments`, `payment_gateways`.

### Paramètres système
- Nom du système, timezone, session courante, devise.
- Fonctionnalités du site public (features) : CRUD.
- Site web : bannière, sous-titres, liens sociaux, logo, textes, FAQ (CRUD), événements publics.
- SMTP : protocole, crypto, hôte, port, utilisateur, mot de passe.
- « À propos », code d'achat Envato, page d'aide.
- Passerelles de paiement : PayPal, Stripe, Razorpay, Paytm, Flutterwave, Paystack (mode test/live, clés).
- Paiement hors ligne : statut + instructions + fichier.
- reCAPTCHA (clé site / clé secrète / activation).
- Clés API YouTube et Vimeo.
- Logo et favicon.

### Divers
- Profil, changement de mot de passe, langue.
- Messages internes (conversations).

---

## 3. Admin d'école

### Utilisateurs
- CRUD **admins**, **enseignants**, **comptables**, **bibliothécaires**, **parents**, **élèves**.
- Profils détaillés, pièces jointes/documents par utilisateur (upload, suppression), changement de mot de passe.
- Activation/désactivation de compte avec motif (`disable_reason`).
- **Permissions de menu** par admin (`menu_permission`) et **permissions enseignants** (`teacher_permissions`).
- Carte d'identité élève (ID card) imprimable.
- Import d'admission en masse (fichier Excel, modèle CSV/template, aperçu CSV).
- Admission en ligne (formulaire public) et admission hors ligne (individuelle, groupée, Excel).

### Structure académique
- **Classes** (CRUD) + **sections** par classe.
- **Salles de classe** (class rooms).
- **Départements**.
- **Matières** (subjects), rattachées aux classes/sections.
- **Sessions** académiques (CRUD, activation).
- **Promotion** des élèves vers la classe suivante.

### Examens et évaluation
- **Catégories d'examens** (CRUD).
- **Examens** (CRUD), export des examens.
- **Cartes d'admission** (admit cards) : modèles, logo gauche/droit, signature, image de fond, centre d'examen, impression et filtres.
- **Notes** : saisie par examen/classe/matière, liste, export PDF.
- **Gradebook** : notes par élève et par catégorie d'examen, commentaires.
- **Barèmes/notes** (grades) : CRUD, calcul de mention à partir d'une note.
- **Bulletins/impressions** de notes.

### Présences
- Saisie des présences quotidiennes (élèves et enseignants), filtre par classe/section/date, export CSV.

### Emplois du temps et programme
- **Routines** (emploi du temps) : ajout, liste, édition, suppression.
- **Syllabus** : ajout, liste, édition, suppression, téléchargement de fichiers.

### Finances
- **Frais scolaires** (`student_fee_managers`) : création par élève/classe, édition, suppression, facture, export CSV, impression PDF, filtres par date/classe/statut.
- **Paiements hors ligne en attente** : validation/rejet.
- **Dépenses** : CRUD + catégories de dépenses.
- Historique de paiement, méthodes de paiement par école, devises.
- Abonnement de l'école : achat, paiement en ligne, paiement hors ligne, suivi.

### Communication
- **Panneau d'affichage** (noticeboard) : CRUD.
- **Événements** : CRUD, visibles par les autres rôles.
- **Messagerie interne** : fils de discussion, chat individuel.
- **Feedback/plaintes** : liste, création, édition, suppression.
- **SMS** (addon `sms_center`) et intégration Twilio dans les dépendances.

### Paramètres d'école
- Réglages généraux de l'école, logos, devise.
- Configuration des passerelles de paiement par école.
- Gestion de session, profil, mot de passe, langue.

---

## 4. Enseignant

- Tableau de bord.
- **Présences** : saisie et consultation par classe/section, export CSV.
- **Notes** : saisie et liste par examen/classe/matière.
- **Gradebook** : notes par élève.
- **Examens** : liste par classe, export.
- **Emploi du temps** : consultation de ses cours.
- **Syllabus** : consultation, création de leçon/programme, suppression.
- **Matières** assignées.
- Panneau d'affichage et événements.
- **Feedback** : création/édition de ses retours.
- Messagerie interne.
- Profil, mot de passe, langue.

---

## 5. Élève

- Tableau de bord.
- Liste des enseignants.
- **Présences** : consultation, filtre, export CSV.
- **Emploi du temps**, **matières**, **syllabus** (avec téléchargement).
- **Notes**, **gradebook**, bulletins.
- **Bibliothèque** : catalogue de livres, livres empruntés.
- **Frais** : consultation, paiement en ligne (PayPal/Stripe/Razorpay/Paytm/Flutterwave/Paystack/offline), facture, export.
- Panneau d'affichage, événements.
- **Plaintes/réclamations** (complain).
- **Devoirs** (addon `assignments` : liste, questions, résultats).
- **Cours en ligne** (addon `online_courses`) et **classe live** (addon `online_live_class`).
- Messagerie interne.
- Profil, mot de passe, langue.

---

## 6. Parent

- Tableau de bord, liste des enfants, liste des enseignants.
- Carte d'identité de l'enfant.
- **Présences** de l'enfant : filtre, export CSV.
- **Emploi du temps**, **matières**, **syllabus** de l'enfant.
- **Notes**, **gradebook**, bulletins.
- **Frais** : consultation, paiement en ligne/hors ligne, facture, export.
- Panneau d'affichage, événements.
- **Feedback** sur l'école.
- Messagerie interne.
- Profil, mot de passe, langue.

---

## 7. Comptable

- Tableau de bord.
- **Frais scolaires** : liste, création, édition, suppression, facture, export CSV, impression PDF.
- **Paiements hors ligne** : validation/rejet.
- **Dépenses** et **catégories de dépenses** : CRUD.
- Panneau d'affichage, événements.
- Messagerie interne.
- Profil, mot de passe, langue.
- Accès conditionnels aux addons `hr_management` et `inventory_manager`.

---

## 8. Bibliothécaire

- Tableau de bord.
- **Livres** : CRUD (titre, auteur, code, quantité, rayon, etc.).
- **Emprunts** : création, édition, retour, suppression.
- Panneau d'affichage, événements.
- Messagerie interne.
- Profil, mot de passe, langue.
- Accès conditionnel à l'addon `hr_management`.

---

## 9. Site public (frontend)

- Page d'accueil marketing : bannière, fonctionnalités, témoignages/statistiques.
- Liste des fonctionnalités du produit (CRUD depuis le Super Admin).
- FAQ publique (CRUD).
- Événements publics.
- Formulaire de création d'école (inscription SaaS) avec e-mail de confirmation.
- Page de connexion, mot de passe oublié, réinitialisation.
- Pied de page configurable (texte, liens, réseaux sociaux).
- Option d'activer/désactiver le site public (`frontend_view`).

---

## 10. API mobile (Sanctum)

- `POST /api/login` : authentification, retour du token.
- `GET /api/user` : utilisateur courant.
- Authentifié : `user_details`, `routine`, `attendance`, `subjects`, `syllabus_list`, `teacher_list`, `book_list`, `book_issue_list`, `exam_list`, `marks`, `profile_update`, `fee_list`, `change_profile_photo`, `logout`, `account_delete`.

---

## 11. Notifications et e-mails

- Templates d'e-mail : nouvel utilisateur, création d'école, e-mails aux étudiants, approbation super-admin, abonnement.
- Envoi SMTP configurable.
- SMS via Twilio (dépendance présente) et addon `sms_center`.
- Notifications internes via messagerie et panneau d'affichage.

---

## 12. Ce qui manque ou reste fragile (état du code)

**Technique**
- Pas de tests automatisés exploitables (PHPUnit présent, aucun test métier).
- Pas de `.gitignore` ; `.env` avec `APP_KEY` est versionné.
- Contrôleurs très volumineux (`AdminController.php` ≈ 4 990 lignes), logique métier dans les contrôleurs.
- Mélange de domaines : paiements, notes, réglages, utilisateurs dans les mêmes contrôleurs.
- Migrations présentes mais l'installation réelle passe par un `install.sql` monolithique : risque de divergence.
- `APP_DEBUG` vide dans `.env` versionné, `minimum-stability: dev` dans composer.
- Pas de queue/worker pour les e-mails et SMS (driver `sync`).
- Pas de politique de sauvegarde, pas de journal d'audit des actions admin.
- Sécurité : vérification du code d'achat Envato contournée (version « nulled »), formulaires sans politique de mot de passe forte visible, uploads de documents sans contrôle de type évident.

**Fonctionnel**
- Pas de gestion de cantine, transport, infirmerie, dortoir (seulement en addons payants).
- Pas de vraie gestion de la scolarité par **trimestres/séquences** ni de coefficients par matière : les notes sont saisies par examen, sans moyenne pondérée ni bulletin officiel.
- Pas de gestion des **séries/filières** (A, C, D, E, TI…), des **parcours LMD**, des **UE/crédits**.
- Pas de gestion des **concours/examens nationaux** (BEPC, Probatoire, Bac, GCE O/A Level, BTS, HND) ni des centres d'examen.
- Pas de paiement **Mobile Money** (MTN MoMo, Orange Money), pourtant standard au Cameroun.
- Pas de gestion des **bourses/aides**, des **assurances scolaires**, des **visites médicales**.
- Pas de gestion des **personnels non enseignants** (surveillants, censeurs, proviseurs) ni des organigrammes.
- Pas de gestion documentaire officielle (arrêtés d'ouverture, agréments, rapports ministériels).
