# IDEAL — Spécification fonctionnelle et technique maîtresse
## Référence officielle de conception et de construction — MVP 1.0

**Dépôt :** https://github.com/lunderclub9-gif/Ideal2026  
**Langue du document et de l'interface :** français uniquement  
**Statut :** spécification de référence initiale  
**Produit :** application Windows locale de gestion intégrée pour une entreprise algérienne de travaux industriels et de services sur chantiers.

> Cette spécification décrit le produit attendu. Elle ne prouve pas que les fonctionnalités sont déjà développées.

---

# 0. Instructions impératives à l'agent de développement

Tu es l'ingénieur logiciel responsable de transformer cette spécification en une application Windows stable, utilisable quotidiennement et maintenable pendant plusieurs années.

## 0.1 Mission

Construire IDEAL pour gérer notamment le sablage industriel, le ponçage, la préparation des surfaces, la peinture, les revêtements Epoxy/Résine, les interventions sur les sites des clients, les équipes, les employés, les matériaux, les équipements, les véhicules, les achats, les coûts, les factures et les encaissements.

Le produit doit relier les opérations. Il ne doit pas être une collection de pages indépendantes.

## 0.2 Règles non négociables

1. Interface en **français uniquement**. Aucun libellé arabe ou anglais visible dans l'application finale, sauf noms propres, références ou termes techniques indispensables.
2. Une seule identité de connexion partagée. **Ne pas créer de comptes de connexion par employé, de rôles de connexion multiples ou de système multi-utilisateurs.**
3. Le nom du responsable d'une opération est une information d'audit déclarative ; ce n'est pas un compte de connexion.
4. Fonctionnement local et hors ligne. Aucune dépendance à un abonnement, à un cloud obligatoire ou à une API payante.
5. Aucune IA, génération IA ou assistant IA dans IDEAL.
6. Devise par défaut : DZD. Les paramètres fiscaux et sociaux restent configurables et doivent être validés par un comptable algérien avant usage légal.
7. Aucune donnée de démonstration dans une installation de production. Les données fictives sont réservées aux tests automatisés ou à une démonstration isolée.
8. Ne jamais supprimer silencieusement une transaction financière, une présence approuvée, un mouvement de stock validé ou un historique contractuel. Utiliser annulation, contrepassation, correction tracée ou archivage.
9. Ne jamais modifier directement les quantités de stock, les soldes ou les coûts calculés sans passer par le service métier responsable.
10. Aucune migration destructive sans sauvegarde vérifiée, plan de retour arrière et test sur copie.
11. Aucun bouton décoratif ou sans action. Toute action visible fonctionne ou est désactivée avec explication.
12. Ne jamais déclarer une phase terminée sans tests exécutés, résultats consignés et critères d'acceptation satisfaits.
13. **Arrêt obligatoire à la fin de chaque phase :** présenter le rapport et demander explicitement à l'utilisateur s'il autorise la phase suivante. Ne pas enchaîner automatiquement.
14. Toute amélioration découverte doit être expliquée avec bénéfices, risques et coût. Les corrections sûres dans le périmètre approuvé peuvent être appliquées. Tout changement de règle métier, données, migration, architecture ou périmètre demande l'accord préalable de l'utilisateur.
15. Ne pas écraser le travail existant, ne pas force-push, ne pas fusionner vers main et ne pas publier de version de production sans autorisation explicite.
16. Ne jamais inventer les informations réelles : identité légale, salariés, soldes d'ouverture, prix, contrats, taux fiscaux, coordonnées bancaires et règles comptables.

## 0.3 Statut des décisions

- **DÉCIDÉ :** règle de produit à respecter.
- **CONFIGURABLE :** valeur modifiable dans l'application sans modifier le code.
- **À VALIDER PAR LE COMPTABLE :** règle légale, fiscale, sociale ou comptable.
- **À FOURNIR PAR L'ENTREPRISE :** donnée réelle à saisir, jamais à inventer.
- **V2 :** fonctionnalité reportée après le MVP 1.0.
- **PROPOSITION DE L'AGENT :** amélioration à présenter et justifier avant adoption si elle change le périmètre.

---

# 1. Vision et périmètre

## 1.1 Vision

IDEAL est le poste de pilotage administratif et opérationnel de l'entreprise. Il doit répondre à ces questions :

- Quels projets sont en cours, en retard, bloqués ou terminés ?
- Quels clients doivent de l'argent ? Quelles factures arrivent à échéance ?
- Combien chaque projet a-t-il réellement coûté et rapporté ?
- Quels employés ont travaillé, sur quel chantier et combien leur est dû ?
- Quelles équipes, machines et véhicules sont disponibles ?
- Où se trouvent les matériaux ? Quelles quantités sont disponibles, réservées ou consommées ?
- Quelles commandes attendent une réception ?
- Quelles machines doivent être entretenues ?
- Quels documents et preuves sont liés à chaque opération ?
- Les sauvegardes sont-elles récentes et restaurables ?

## 1.2 Objectifs MVP 1.0

- Centraliser les données dans une base locale fiable.
- Relier clients, devis, contrats, projets, équipes, présences, matériaux, achats, factures et paiements.
- Suivre les coûts prévisionnels et réels des projets.
- Produire les documents et rapports courants.
- Protéger les données contre les erreurs, pannes et mises à jour.
- Installer et lancer l'application comme un logiciel Windows classique.
- Fonctionner sur un ordinateur modeste, cible de référence Windows 11 avec 4 Go de RAM.

## 1.3 Hors périmètre MVP — V2 ou ultérieur

- Application mobile native et accès distant.
- Portail client ou fournisseur en ligne.
- Synchronisation cloud obligatoire.
- Multi-sociétés.
- Comptabilité légale complète et déclarations officielles automatiques.
- Paie certifiée juridiquement sans validation professionnelle.
- Signature électronique avancée.
- Planification industrielle complexe ou optimisation automatique.
- IA, prévisions IA et télématique GPS.
- Dépréciation comptable avancée des immobilisations.
- Gestion avancée des appels d'offres.
- Entrepôt 3D interactif.
- Utilisation massive de codes-barres/QR.

---

# 2. Architecture technique cible

## 2.1 Décision d'architecture

Pour un logiciel mono-poste, local et léger, privilégier une architecture Electron sans serveur HTTP local si celui-ci n'apporte pas une valeur indispensable :

- **Electron :** cycle de vie, fenêtres, fichiers, installateur et mises à jour.
- **React + TypeScript + Vite :** interface.
- **Processus principal Electron :** accès contrôlé à la base, fichiers, sauvegardes et services système.
- **IPC typé :** communication explicite entre interface et processus principal.
- **Services métier :** règles des projets, stocks, paie, finance, achats, etc.
- **Repositories :** accès aux données SQLite.
- **SQLite :** stockage local transactionnel.
- **better-sqlite3** ou alternative native équivalente justifiée : accès SQLite depuis le processus principal.
- **electron-builder + NSIS :** installateur Windows.
- **electron-updater :** mises à jour depuis les Releases stables, après validation technique.

Un serveur Express local n'est pas nécessaire par défaut. Si l'analyse prouve qu'il faut le conserver, l'agent explique le besoin, les ports, l'authentification, les risques localhost et le cycle de vie avant décision. Ne pas ajouter un serveur et une surface d'attaque sans nécessité.

## 2.2 Diagramme d'architecture

~~~mermaid
flowchart TB
  U[Utilisateur Windows] --> UI[Interface React / TypeScript]
  UI --> PRE[Preload sécurisé]
  PRE --> IPC[API IPC typée et validée]
  IPC --> APP[Services applicatifs]
  APP --> DOM[Services métier]
  DOM --> REP[Repositories]
  REP --> DB[(SQLite locale)]
  APP --> FS[Gestionnaire de fichiers]
  FS --> DOCS[(Documents et pièces jointes)]
  APP --> BK[Service de sauvegarde]
  BK --> BACK[(Sauvegardes locales ou support externe)]
  APP --> AUD[Journal d'audit]
  AUD --> DB
  UP[Gestionnaire de mise à jour] --> GH[GitHub Releases]
~~~

## 2.3 Sécurité Electron obligatoire

- nodeIntegration désactivé.
- contextIsolation activé.
- sandbox activé lorsque compatible avec les composants.
- webSecurity activé.
- Politique CSP restrictive.
- Preload minimal avec contextBridge.
- Ne jamais exposer ipcRenderer directement à React.
- Valider le canal IPC, le type, la taille et les valeurs de chaque argument.
- Vérifier le sender de chaque message IPC.
- Refuser navigation externe non autorisée et fenêtres non contrôlées.
- Ne jamais exécuter du code distant téléchargé.
- Ouvrir les liens externes uniquement après validation d'une URL HTTPS autorisée.
- Garder Electron et ses dépendances à jour.
- Ne jamais désactiver Windows Defender ou SmartScreen.
- Journaliser les erreurs sans mots de passe, clés de récupération, tokens ni données bancaires complètes.

Référence officielle : https://www.electronjs.org/docs/latest/tutorial/security

## 2.4 Organisation de code recommandée

Adapter aux fichiers réellement créés, en conservant la séparation logique :

~~~text
src/
  main/
    app/
    ipc/
    database/
      migrations/
      repositories/
    services/
    security/
    files/
    backup/
    updater/
  preload/
  renderer/
    app/
    components/
    layouts/
    modules/
      dashboard/
      clients/
      fournisseurs/
      projets/
      devis/
      equipes/
      employes/
      presences/
      paie/
      stocks/
      achats/
      equipements/
      vehicules/
      finances/
      qhse/
      documents/
      rapports/
      parametres/
    styles/
  shared/
    contracts/
    validation/
    types/
tests/
  unit/
  integration/
  e2e/
docs/
  decisions/
  diagrams/
  test-reports/
~~~

L'interface ne contient pas les règles métier. Les services métier ne dépendent pas des composants React. Les contrats partagés définissent les échanges IPC et leurs validations.

---

# 3. Identité, connexion et sécurité des données

## 3.1 Compte unique

Au premier lancement :

1. Afficher la création du compte unique.
2. Demander identifiant, mot de passe et confirmation.
3. Générer un code de récupération aléatoire à forte entropie.
4. Montrer ce code une seule fois et demander de le conserver hors du PC.
5. Enregistrer le hash du mot de passe et le hash du code, jamais les valeurs en clair.
6. Désactiver la création d'un second compte dans l'interface et dans les services.

Aux lancements suivants : connexion obligatoire.

Fonctions : connexion, déconnexion, changement de mot de passe après saisie de l'ancien, récupération via code secret, limitation progressive des tentatives, verrouillage temporaire, verrouillage après inactivité configurable.

Utiliser Argon2id si une dépendance native fiable et compatible avec l'installateur est validée ; sinon conserver scrypt correctement paramétré. Ne jamais stocker un mot de passe réversible à la place d'un hash.

## 3.2 Récupération

La récupération exige le code secret. Ne créer aucune porte dérobée. Si le code est perdu, la procédure doit préserver les données et exiger une intervention locale documentée. Le changement de mot de passe ne supprime jamais les données métier.

## 3.3 Audit sans comptes multiples

Les opérations sensibles enregistrent :

- date de création et modification ;
- type d'action ;
- entité et identifiant ;
- ancienne valeur/nouvelle valeur ou résumé contrôlé ;
- nom de l'opérateur déclaré ;
- motif obligatoire pour correction, annulation ou dérogation.

L'application ne doit pas prétendre authentifier l'identité personnelle de l'opérateur puisque le compte est partagé. Le champ opérateur est une déclaration de responsabilité, pas une preuve d'identité.

---

# 4. Référentiel métier et règles transversales

## 4.1 Identifiants et numérotation

Chaque entité reçoit un identifiant technique stable (UUID ou entier non réutilisable) et un numéro métier lisible. Exemples configurables :

- CLI-000001
- FOU-000001
- EMP-000001
- PRO-2026-0001
- DEV-2026-0001-V1
- FAC-2026-0001
- ACH-2026-0001
- MVT-2026-000001

Ne jamais réutiliser un numéro annulé. Formats et préfixes configurables. Les numéros des documents émis ne changent pas.

## 4.2 États génériques

Utiliser des états explicites et des transitions contrôlées : Brouillon, En attente, Validé, Refusé, Annulé, Archivé. Les états spécifiques sont décrits dans chaque module.

## 4.3 Suppression et archivage

- Référence jamais utilisée : suppression possible si aucune dépendance.
- Client, fournisseur, employé, équipe, projet ou équipement déjà utilisé : archivage/désactivation.
- Document émis : annulation tracée ou document rectificatif.
- Mouvement de stock validé : mouvement inverse, jamais effacement.
- Transaction financière validée : contrepassation/correction liée à l'original.
- Présence ou paie clôturée : correction par ajustement avec motif et historique.
- Pièce jointe : suppression seulement après vérification des références et de la politique de conservation.

## 4.4 Recherche

Recherche globale sur numéros, noms, téléphones, références, projets et documents ; recherche locale par module ; filtres combinables ; tri ; pagination ; ouverture de la fiche depuis les résultats. Recherche tolérante à la casse et aux espaces. Ne pas charger des milliers de lignes simultanément.

## 4.5 Paramètres

Centraliser identité de l'entreprise, logo, adresse, téléphone, devise, formats, numérotation, calendrier, jours ouvrés, règles de présence, catégories, unités, taux configurables, modèles de documents, sauvegardes, mises à jour, apparence et préférences.

Les modifications sensibles sont journalisées. Les paramètres historiques utilisés dans un document clôturé restent conservés comme instantané.

---

# 5. Modules fonctionnels

## 5.1 Tableau de bord

Afficher les données réelles :

- projets actifs, bloqués et en retard ;
- devis en attente ;
- chiffre d'affaires facturé et encaissé par période ;
- dépenses et engagements ;
- créances clients et dettes fournisseurs ;
- soldes caisses et banques ;
- masse salariale due/payée ;
- présence à valider ;
- alertes de stock minimum ;
- achats en attente de réception ;
- machines en maintenance et documents expirant bientôt.

Chaque indicateur ouvre la liste détaillée des opérations sources. Afficher période et date d'actualisation. Distinguer prévisionnel, facturé, encaissé et dépensé. Ne jamais présenter une estimation comme une certitude comptable.

## 5.2 Clients et CRM

Fiche client : code, type (personne/entreprise), raison sociale/nom, identifiants légaux si fournis, adresse, wilaya, commune, contacts, téléphone, email, conditions de paiement, notes et pièces jointes, historique des contacts, devis, contrats, projets, factures, encaissements et solde.

Pipeline devis : Nouveau → Préparé → Envoyé → En négociation → Accepté / Refusé / Expiré. Chaque étape est datée et historisée.

## 5.3 Fournisseurs

Fiche fournisseur : identité, contacts, adresses, catégories de produits/services, conditions et délais de paiement, coordonnées de paiement, justificatifs, historique des prix, devis reçus, commandes, réceptions, factures, paiements, dettes, délais, qualité et fiabilité.

Les évaluations doivent être explicables à partir de données observables : retards, conformité, prix et qualité.

## 5.4 Employés et ressources humaines

Un dossier unique par personne, conservé après son départ.

Champs : matricule, nom, prénom, photo facultative, coordonnées, adresse, contact d'urgence, métier, spécialités, expérience, qualifications, poste/responsabilité, équipe principale, documents, certificats, informations bancaires/CCP si nécessaires, statut et notes.

Historique : contrats, affectations, rémunérations avec date d'effet, présences, congés, avances, prêts, paiements et projets.

Types : permanent, temporaire, contractuel ou type configurable. Un salarié peut changer d'équipe sans nouveau dossier. Les données sensibles sont masquées dans les écrans et exports qui n'en ont pas besoin. Archiver un salarié parti en conservant son historique.

## 5.5 Équipes

Fiche équipe : code, nom, chef, membres, spécialités, équipe mixte ou spécialisée, matériel affecté, planning, projets actuels/passés, présence et historique.

Un salarié peut avoir une équipe principale et une affectation temporaire datée. Un chef peut encadrer plusieurs équipes si autorisé. Toute affectation a des dates de début et de fin.

## 5.6 Présences

Le chef d'équipe prépare la présence quotidienne de son équipe ; l'administration contrôle et approuve.

États : Journée complète, Demi-journée, Absence, Repos, Congé, Maladie, Mission ou autre état configurable.

Règles décidées :

- La rémunération journalière se base sur des unités de jour, pas sur le calcul automatique des minutes.
- Journée complète = 1 unité ; demi-journée = 0,5 par défaut ; absence = 0.
- Les heures début/fin sont informatives, pas la base automatique de paie.
- Calendrier par défaut : dimanche à jeudi ouvrés ; vendredi et samedi généralement repos. Configurable.
- Un jour de repos n'est pas une absence.
- Pas de majoration automatique du vendredi, samedi ou jour férié sans règle validée.
- Un employé peut répartir une journée entre plusieurs projets, mais la somme des allocations ne dépasse pas 1 unité. Exemple : 0,5 projet A + 0,5 projet B.
- Toute dérogation exige motif et approbation.

Workflow : Brouillon → Soumis → À vérifier → Approuvé → Clôturé. Une correction après clôture crée un ajustement tracé.

## 5.7 Paie et avances

Deux modèles :

1. Salaire journalier : tarif propre à chaque salarié, totalisé mensuellement à partir des unités de présence admissibles.
2. Salaire mensuel fixe : montant défini avec dates d'effet et règles d'absence/ajustement configurables.

Composants : salaire de base, primes, retenues, avance, remboursement de prêt, ajustement et autres rubriques configurables.

- Une avance est une somme versée à déduire du solde de paie.
- Un prêt est une dette distincte avec échéancier.
- Paiement en espèces, banque ou mixte ; paiement partiel permis.
- Afficher montant calculé, approuvé, payé et restant séparément.
- Un changement de tarif prend effet à une date ; il ne recalcule pas les périodes clôturées.
- La clôture mensuelle verrouille la période ; correction via ajustement tracé.
- Le coût salarial est affecté aux projets à partir des allocations de présence, sans être comptabilisé une deuxième fois lors du paiement de la paie.
- Fiscalité, cotisations et bulletins à valeur légale : validation par comptable algérien.

## 5.8 Projets et chantiers

Cycle : Demande client → Visite technique → Estimation → Devis → Négociation → Acceptation/commande/contrat → Planification → Exécution → Contrôle qualité → Facturation → Encaissement → Réception → Clôture.

Un projet urgent peut commencer avant contrat uniquement avec autorisation documentée, motif, responsable et limite de risque.

Fiche projet :

- code, nom, client, contact, lieu du chantier ;
- type de service ;
- responsable et équipes ;
- dates prévues/réelles ;
- statut, priorité, avancement ;
- devis et versions, contrat/bon de commande ;
- tâches et jalons ;
- matériaux prévus, réservés, sortis, consommés et retournés ;
- employés et allocations de jours ;
- machines, véhicules et transports ;
- dépenses directes et services externes ;
- journal quotidien, photos et pièces jointes ;
- contrôles qualité, incidents et reprises ;
- factures, acomptes, encaissements et solde ;
- coûts prévus/réels, revenus et marge.

États : Prospect, Préparation, En attente d'approbation, Planifié, En cours, Suspendu/Bloqué, Contrôle, À facturer, Terminé, Clôturé, Annulé.

Clôture : tâches critiques terminées, réception documentée ou exception approuvée, matériaux restitués/régularisés, coûts connus ou explicitement estimés, facturation et créances visibles.

## 5.9 Devis et bibliothèque de prestations

Créer une bibliothèque réutilisable : Sablage, Ponçage, Peinture, Epoxy, Résine, préparation, transport, location et autres prestations.

Chaque prestation peut définir unité de vente (m², m³, kg, tonne, pièce, jour, intervention, forfait), méthode de mesure, consommation indicative de matériaux, main-d'œuvre indicative, équipement nécessaire, rendement indicatif, coût de référence, prix de vente suggéré, notes et exclusions.

Ces valeurs sont des modèles modifiables, jamais des consommations réelles automatiques.

Le devis permet plusieurs lignes, quantités, prix, remises, frais, conditions, délais, validité, exclusions, acompte et observations. Calculs HT/TVA/TTC configurables ; taux applicables à valider.

Versionnement V1, V2, V3. Une nouvelle version ne détruit jamais une version envoyée ou acceptée. Enregistrer l'instantané des prix, paramètres et descriptions. Distinguer coût estimé, prix de vente, marge estimée et montant facturable.

## 5.10 Tâches et planning

Tâches : À faire → En cours → Bloqué → En attente → Terminé.

Champs : projet, responsable, équipe, dates prévues, priorité, dépendances simples, description, pièces jointes et commentaire.

MVP : liste, Kanban simple et calendrier/Gantt léger. Détecter les conflits évidents d'affectation d'une équipe, machine ou véhicule. Pas de moteur d'optimisation complexe.

## 5.11 Journal quotidien de chantier

Rapport par projet/site et date :

- météo facultative ;
- équipes et employés présents ;
- tâches exécutées ;
- quantités et unités réalisées ;
- progression et blocages ;
- matériaux sortis, consommés, restants et retournés ;
- machines utilisées et heures de fonctionnement (maintenance/coût, pas calcul automatique du salaire) ;
- véhicules, transport et carburant ;
- photos avant/après ;
- incidents, qualité, retards, décisions et commentaires ;
- auteur déclaré, vérificateur et date d'approbation.

Réutiliser les données de présence, stock et affectation existantes. Ne pas ressaisir la même information. Le journal propose les données existantes à confirmer.

## 5.12 Entrepôts, stock et matériaux

Emplacements : dépôt central, dépôts secondaires, véhicule si nécessaire, stock de chantier et zone quarantaine.

Article : code, nom, catégorie, description, unité principale, unités d'achat, conversions définies, seuil minimum, emplacement, fournisseur préféré, lots, péremption et fiche de sécurité si applicable.

Unités : Litre, Kg, Tonne, m², m³, Pièce, Carton, Sac, Rouleau. Une conversion n'est permise que si définie et cohérente. Ne jamais convertir arbitrairement des unités incompatibles.

Afficher séparément : quantité physique disponible, réservée, en quarantaine et projetée. Empêcher le stock négatif par défaut. Toute exception exige approbation et motif.

Mouvements : Réception, Sortie chantier, Transfert, Retour, Ajustement d'inventaire, Perte/Casse, Mise en quarantaine, Libération. Chaque mouvement contient source, destination, article, quantité, unité, lot, date, référence, auteur et approbation si nécessaire.

Coût : coût moyen pondéré comme méthode de gestion proposée, après validation comptable. Conserver les coûts historiques sur mouvements et documents. Le coût d'achat ne devient pas automatiquement un coût projet : le coût projet des matériaux est reconnu selon la sortie/consommation attribuée au projet ; les retours corrigent la consommation.

Lots et dates de péremption activables pour les matériaux concernés, particulièrement Epoxy, Résine et Peinture. Stocker fiches SDS/FDS et consignes de sécurité fournies.

## 5.13 Achats et réceptions

Flux standard :

Demande interne → Vérification stock → Demande d'achat → Comparaison des offres → Approbation → Bon de commande → Réception/contrôle → Entrée en stock → Facture fournisseur → Paiement.

- Commande ≠ réception.
- Réception enregistre quantités réellement reçues et écarts.
- Réception partielle autorisée.
- Facture fournisseur reliée à une ou plusieurs réceptions selon la politique.
- Factures, avoirs, échéances et paiements suivis.
- Achats urgents via circuit simplifié, plafond et motif configurables.
- Comparaison fournisseurs : prix, délai, conformité, frais et conditions.
- Ne pas créer un double coût projet lorsque le matériau reçu est ensuite sorti du stock.

## 5.14 Véhicules et équipements

Véhicule : immatriculation, marque/modèle, achat, documents, assurance, contrôle, conducteur, compteur, carburant, trajets, incidents, maintenance et frais.

Équipement : code, catégorie, marque/modèle, numéro de série, achat, état, emplacement, responsable, projet, heures d'utilisation, consommables, pièces, pannes et interventions.

Statuts : Disponible, Affecté, En utilisation, En maintenance, En panne, Retiré.

Réservation datée pour éviter l'affectation simultanée à deux projets. Alerte si équipement en panne ou en maintenance. Maintenance préventive par date, compteur ou heures.

Le coût d'utilisation peut être suivi par projet. La méthode est configurable et ne doit pas inventer une dépréciation comptable officielle.

## 5.15 Finances et trésorerie

Périmètre administratif MVP :

- plusieurs caisses et comptes bancaires ;
- encaissements clients ;
- paiements fournisseurs ;
- dépenses directes et générales ;
- factures clients et fournisseurs ;
- acomptes, échéances, paiements partiels et soldes ;
- dettes clients et fournisseurs ;
- paie payée/restante ;
- transferts entre comptes ;
- rapprochement bancaire manuel ;
- catégories et justificatifs ;
- rapport de trésorerie par période.

Règles :

- distinguer facture/engagement, charge, paiement et transfert ;
- transfert entre comptes = ni revenu ni dépense ;
- facture émise ≠ facture encaissée ;
- dépense payée ne doit pas être comptée deux fois ;
- paie payée ne recrée pas le coût salarial déjà reconnu ;
- transactions validées immuables ; correction par contrepassation liée ;
- chaque paiement relié à sa facture/obligation si elle existe ;
- conserver modes, références et justificatifs.

Comptabilité en partie double complète, plan comptable officiel, journaux légaux, bilan, compte de résultat officiel, TVA déclarative et déclarations sociales : hors certification MVP, validation professionnelle obligatoire.

## 5.16 Rentabilité des projets

Présenter séparément :

- revenu contractuel/devis accepté ;
- revenu facturé ;
- revenu encaissé ;
- coûts prévus ;
- coûts réellement engagés ;
- coûts réellement consommés/affectés ;
- paiements effectués ;
- marge estimée et marge calculée.

Formule de gestion : **Marge opérationnelle estimée = Revenu de référence - Coûts directs attribués.**

Coûts possibles : main-d'œuvre affectée, matériaux consommés, transport/carburant, location, sous-traitance, frais spécifiques et coût d'équipement selon méthode approuvée.

Ne pas soustraire deux fois les avances ou paiements. Ne pas assimiler trésorerie et rentabilité. Afficher les données manquantes et les estimations.

## 5.17 QHSE — Qualité, hygiène, sécurité et environnement

- EPI : article, taille, date de remise, salarié, état et remplacement.
- Incidents/accidents : date, lieu, personnes concernées, description, action, pièces jointes et suivi.
- Briefings, consignes, formations et certificats.
- Contrôles qualité avec listes configurables.
- Sablage : préparation et propreté du support.
- Ponçage : préparation, régularité et finition.
- Peinture : couches, couverture et finition.
- Epoxy/Résine : préparation, application, durcissement et finition.
- États : Conforme, Non conforme, À corriger, En attente de contrôle.
- Une non-conformité peut créer une tâche de reprise et lier son coût au projet.

Ne pas présenter l'application comme un système de certification QHSE réglementaire.

## 5.18 Documents et archives

Types : devis, contrats, bons de commande, bons de livraison, bons de sortie, factures, reçus, contrats de travail, présences, bulletins, rapports, photos, plans, documents véhicules, maintenance et QHSE.

- Stocker les fichiers hors du dossier d'installation, dans le répertoire de données utilisateur.
- SQLite conserve métadonnées, chemin relatif, type MIME, taille, hash SHA-256 et relations.
- Un document peut être lié à plusieurs entités sans copies inutiles.
- Contrôler extensions, MIME, taille et nom de fichier.
- Éviter chemins arbitraires et traversées de répertoires.
- Prévoir PDF, images, DOCX, XLSX, CSV et formats techniques courants comme pièces jointes.
- Ne pas prétendre prévisualiser un format sans moteur adapté.
- Suppression d'un document lié : confirmation et vérification des références.

## 5.19 Modèles et impressions

Modèles professionnels en français :

- Devis ;
- Facture ;
- Bon de commande ;
- Bon de réception ;
- Bon de livraison ;
- Bon de sortie/retour de stock ;
- Fiche employé ;
- Feuille de présence ;
- État de paie ;
- Reçu de paiement ;
- Rapport journalier ;
- Fiche d'intervention et maintenance ;
- Rapport de contrôle qualité.

Documents : logo, identité de l'entreprise, numéro, date, coordonnées, lignes, totaux, conditions, signatures et mentions configurées. Impression et export PDF. Excel doit produire de vrais classeurs avec cellules, nombres, filtres et formules utiles, pas des captures d'écran.

## 5.20 Paramètres et identité visuelle

Palette : bleu profond #123B68, bleu #2563EB, fond #F4F7FB, blanc #FFFFFF, texte #172033, succès #16A34A, avertissement #F59E0B, erreur #DC2626.

- Mode clair et sombre.
- Barre latérale stable, barre supérieure, recherche globale, notifications, fil d'Ariane.
- Tableaux triables et filtrables, pagination et actions cohérentes.
- Animations courtes : transitions, apparition, feedback de sauvegarde, skeleton loading.
- Respect des préférences Windows de réduction des animations et option pour les désactiver.
- 3D limitée au logo/écran d'accueil ou à un élément léger. Pas de scène 3D permanente.
- Priorité lisibilité, contrastes, accessibilité et performances.

---

# 6. Modèle de données conceptuel

Ce modèle est une base de conception, pas un script SQL définitif. L'agent produit le schéma physique, les clés étrangères, contraintes, index et migrations documentés avant les modules métier.

## 6.1 Entités principales

- Authentification : app_settings, auth_account, audit_events.
- CRM : clients, client_contacts, suppliers, supplier_contacts.
- RH : employees, employee_contracts, employee_rates, employee_documents.
- Équipes : teams, team_memberships, team_assignments.
- Présences : attendance_days, attendance_entries, attendance_project_allocations.
- Paie : payroll_periods, payroll_items, payroll_payments, advances, loans.
- Devis : service_catalog, quotes, quote_versions, quote_lines, contracts.
- Projets : projects, project_tasks, project_assignments, site_daily_reports.
- Stock : warehouses, stock_locations, items, item_units, stock_lots, stock_movements, stock_movement_lines, stock_reservations, stock_counts.
- Achats : purchase_requests, supplier_quotes, purchase_orders, goods_receipts, supplier_invoices.
- Parc : vehicles, equipment, asset_assignments, maintenance_orders, fuel_logs.
- Finance : cash_accounts, bank_accounts, invoices, invoice_lines, payments, expenses, account_transfers, bank_reconciliations.
- QHSE : quality_checks, non_conformities, incidents, ppe_issues.
- Documents : documents, document_links, notifications, backup_history.

## 6.2 Relations principales

~~~mermaid
erDiagram
  CLIENT ||--o{ PROJECT : demande
  CLIENT ||--o{ QUOTE : recoit
  QUOTE ||--o{ QUOTE_VERSION : versionne
  QUOTE_VERSION ||--o{ QUOTE_LINE : contient
  PROJECT ||--o{ PROJECT_TASK : planifie
  PROJECT ||--o{ SITE_DAILY_REPORT : journalise
  PROJECT ||--o{ PROJECT_ASSIGNMENT : mobilise
  TEAM ||--o{ TEAM_MEMBERSHIP : regroupe
  EMPLOYEE ||--o{ TEAM_MEMBERSHIP : appartient
  EMPLOYEE ||--o{ ATTENDANCE_ENTRY : declare
  ATTENDANCE_ENTRY ||--o{ ATTENDANCE_PROJECT_ALLOCATION : repartit
  PROJECT ||--o{ ATTENDANCE_PROJECT_ALLOCATION : recoit
  ITEM ||--o{ STOCK_MOVEMENT_LINE : concerne
  WAREHOUSE ||--o{ STOCK_MOVEMENT : origine_destination
  PROJECT ||--o{ STOCK_MOVEMENT : consomme
  SUPPLIER ||--o{ PURCHASE_ORDER : recoit
  PURCHASE_ORDER ||--o{ GOODS_RECEIPT : receptionne
  PROJECT ||--o{ INVOICE : facture
  INVOICE ||--o{ PAYMENT : regle
  EMPLOYEE ||--o{ PAYROLL_ITEM : remunere
  PROJECT ||--o{ QUALITY_CHECK : controle
  DOCUMENT ||--o{ DOCUMENT_LINK : attache
~~~

## 6.3 Contraintes de données

- Clés étrangères activées.
- Index sur numéros, dates, statuts, noms normalisés et clés relationnelles.
- Unicité des numéros métier.
- Quantités positives pour les mouvements normaux ; le sens est porté par le type.
- Allocation quotidienne d'un salarié entre projets : somme <= 1, contrôlée transactionnellement.
- Paiements cumulés ne dépassant pas le montant dû, sauf avoir/remboursement explicite.
- Stock négatif interdit par défaut.
- Réception partielle ne clôture pas artificiellement une commande.
- Facture et version de devis émis gardent leur instantané historique.
- Montants stockés en unités monétaires entières (ou précision décimale maîtrisée), jamais en flottants binaires non contrôlés.
- Dates stockées en format ISO 8601 cohérent.
- Opérations composées exécutées dans des transactions SQLite atomiques.

---

# 7. Diagrammes des flux opérationnels

## 7.1 Demande à clôture du projet

~~~mermaid
flowchart TD
  A[Demande client] --> B[Visite et analyse]
  B --> C[Estimation technique et cout]
  C --> D[Devis V1]
  D --> E{Client accepte ?}
  E -- Non --> F[Negociation / nouvelle version]
  F --> D
  E -- Oui --> G[Contrat ou bon de commande]
  G --> H[Validation et planification]
  H --> I[Affecter equipe, materiel et ressources]
  I --> J[Execution et journal quotidien]
  J --> K[Suivi cout, stock et qualite]
  K --> L{Travaux conformes et termines ?}
  L -- Non --> M[Correction / reprise / blocage]
  M --> J
  L -- Oui --> N[Reception / PV]
  N --> O[Facturation]
  O --> P[Encaissements et suivi du solde]
  P --> Q[Revue finale des couts]
  Q --> R[Cloture du projet]
~~~

## 7.2 Stock et achat

~~~mermaid
flowchart TD
  A[Demande de materiau] --> B[Verifier stock disponible]
  B --> C{Quantite suffisante ?}
  C -- Oui --> D[Reservation ou sortie autorisee]
  C -- Non --> E[Demande d'achat]
  E --> F[Comparer fournisseurs]
  F --> G[Approbation]
  G --> H[Bon de commande]
  H --> I[Reception physique et controle]
  I --> J{Conforme ?}
  J -- Non --> K[Quarantaine / reclamation]
  J -- Oui --> L[Entree en stock]
  L --> D
  D --> M[Consommation chantier]
  M --> N[Retour du restant / rebut documente]
  N --> O[Stock et cout projet actualises]
~~~

## 7.3 Présence et paie

~~~mermaid
flowchart TD
  A[Chef prepare presence] --> B[Soumission]
  B --> C[Verification administrative]
  C --> D{Valide ?}
  D -- Non --> E[Retour pour correction motivee]
  E --> A
  D -- Oui --> F[Presence approuvee]
  F --> G[Calcul mensuel selon contrat et tarif date]
  G --> H[Verification avances, primes et retenues]
  H --> I[Approbation paie]
  I --> J[Cloture de periode]
  J --> K[Paiement total ou partiel]
  K --> L[Solde restant et cout projet sans doublon]
~~~

## 7.4 Facture et trésorerie

~~~mermaid
flowchart TD
  A[Facture emise] --> B[Creance client]
  B --> C[Encaissement partiel ou total]
  C --> D[Relier au compte caisse ou banque]
  D --> E[Mettre a jour le solde]
  E --> F[Rapprochement bancaire]
  F --> G[Rapport de tresorerie]
  H[Depense ou facture fournisseur] --> I[Dette / engagement]
  I --> J[Paiement]
  J --> K[Sortie du compte]
  K --> F
~~~

---

# 8. Règles financières et anti-double-comptage

L'agent construit un registre de transactions cohérent et traçable.

| Événement | Effet opérationnel | Effet trésorerie | Effet coût projet |
|---|---|---|---|
| Commande fournisseur | Engagement d'achat | Aucun paiement automatique | Aucun coût consommé automatique |
| Réception matériau | Stock augmente | Aucun effet automatique | Aucun coût projet tant que non affecté/consommé |
| Sortie consommée pour projet | Stock diminue | Aucun effet immédiat | Coût matériau du projet |
| Facture client | Créance augmente | Aucun encaissement automatique | Revenu facturé, pas argent reçu |
| Paiement client | Créance diminue | Entrée caisse/banque | Ne crée pas une seconde vente |
| Présence approuvée | Unité de travail validée | Aucun paiement automatique | Coût salarial affecté au projet |
| Paiement salaire | Dette salariale diminue | Sortie caisse/banque | Ne crée pas un second coût salarial |
| Transfert banque/caisse | Solde déplacé | Sortie + entrée liées | Ni revenu ni dépense |
| Achat équipement | Achat/actif selon politique | Sortie éventuelle | Pas de coût projet complet automatique |

Tout état financier doit remonter à ses pièces et opérations sources.

---

# 9. Expérience utilisateur et navigation

## 9.1 Navigation principale

1. Tableau de bord
2. Clients
3. Fournisseurs
4. Projets
5. Devis & Prestations
6. Employés
7. Équipes
8. Présences
9. Paie
10. Stocks & Entrepôts
11. Achats
12. Véhicules
13. Équipements
14. Finances
15. Qualité & Sécurité
16. Documents
17. Rapports
18. Paramètres

Les modules peuvent être regroupés visuellement sans supprimer leur accès.

## 9.2 Règles de chaque écran

Selon le module : page liste avec recherche/filtres/tri/pagination ; bouton Ajouter ; fiche détail ; Modifier ; Archiver/Réactiver ; Supprimer seulement si autorisé ; impression/export ; historique ; pièces jointes ; états vides explicatifs ; validation des champs ; messages en français ; confirmation pour action sensible ; indicateur de chargement et sauvegarde.

## 9.3 États et erreurs

Distinguer chargement, vide, succès, erreur de validation, erreur système, conflit de données, accès refusé, sauvegarde, mise à jour disponible et maintenance.

Ne jamais afficher une réussite avant confirmation de la transaction en base.

---

# 10. Sauvegarde, restauration et continuité

## 10.1 Emplacement

Base et pièces jointes dans un répertoire de données utilisateur stable, séparé du dossier d'installation. Une mise à jour ou désinstallation ne doit pas effacer les données par défaut.

## 10.2 Sauvegarde

- Sauvegarde manuelle depuis Paramètres.
- Sauvegarde automatique configurable, quotidiennement par défaut si l'application est utilisée.
- Sauvegarde cohérente de SQLite et des pièces jointes ensemble.
- Utiliser l'API de sauvegarde SQLite ou une méthode compatible WAL ; ne pas copier aveuglément une base active.
- Manifeste : version de schéma, date, version application, fichiers, tailles et hashes.
- Vérification d'intégrité après création.
- Rétention configurable sans supprimer la dernière sauvegarde saine.
- Export vers disque externe.
- Alerte si espace insuffisant ou sauvegarde échouée.

## 10.3 Restauration

Prévisualiser date, version et intégrité ; avertir que la restauration remplace l'état courant ; créer une sauvegarde de sécurité avant restauration ; vérifier fichiers et hashes ; restaurer DB et pièces jointes ensemble ; lancer contrôles d'intégrité et migrations compatibles ; présenter le résultat. Ne jamais prétendre qu'une sauvegarde est valide si sa restauration n'a pas été testée.

## 10.4 Migrations

- Migrations versionnées, ordonnées et idempotence contrôlée.
- Backup avant migration de production.
- Tester depuis la version précédente et une base représentative.
- Vérifier contraintes, nombres de lignes critiques et intégrité.
- Si échec : interrompre l'ouverture normale et proposer diagnostic/restauration ; ne pas continuer avec base partielle.
- Interdire downgrade destructif automatique.

---

# 11. Installateur Windows et mises à jour

## 11.1 Installateur

Créer un installateur NSIS IDEAL-Setup-x.y.z.exe :

- assistant en français ;
- choix de dossier facultatif ;
- raccourcis Bureau et Menu Démarrer ;
- icône IDEAL ;
- option lancer après installation ;
- désinstallation propre sans suppression des données utilisateur sans consentement ;
- fonctionnement sans installation de Node.js, Python ou outils de développement.

## 11.2 Mise à jour

Les mises à jour de production proviennent uniquement de GitHub Releases stables, jamais de branches expérimentales ou de commits de développement.

Flux :

1. Vérifier les mises à jour en arrière-plan au démarrage, sans bloquer l'application.
2. Afficher version actuelle et disponible.
3. Montrer notes de version et taille si disponibles.
4. Téléchargement avec progression.
5. Vérifier intégrité et signature selon le mécanisme de distribution disponible.
6. Demander fermeture/redémarrage au moment adapté.
7. Sauvegarder les données et appliquer les migrations contrôlées.
8. Vérifier le lancement après mise à jour.
9. Conserver rapport de résultat et procédure de récupération.

Ajouter Paramètres → Mise à jour → Rechercher des mises à jour.

## 11.3 Signature et SmartScreen

Ne jamais prétendre qu'un fichier non signé est signé. Sans certificat reconnu, Windows peut afficher un avertissement d'éditeur inconnu. Ne jamais demander de désactiver Defender ou SmartScreen. Si une signature fiable devient disponible, signer les exécutables et vérifier la chaîne. Un certificat ne garantit pas l'absence de tout avertissement.

---

# 12. Qualité logicielle et tests

## 12.1 Pyramide

- Tests unitaires des calculs et règles métier.
- Tests d'intégration services + SQLite.
- Tests de migrations.
- Tests des contrats IPC et validations.
- Tests E2E des parcours utilisateurs.
- Tests d'installation et mise à jour sur Windows propre.
- Tests de restauration réelle.
- Tests de performance et mémoire.

## 12.2 Scénario E2E obligatoire

1. Créer un client.
2. Créer un devis de 500 000 DZD (donnée de test uniquement).
3. Créer une version V2 et conserver V1.
4. Accepter le devis et ouvrir le projet.
5. Affecter une équipe et des employés.
6. Créer une demande de matériau.
7. Vérifier le stock ; acheter le manque.
8. Réceptionner une partie puis le reste.
9. Sortir les matériaux pour le projet.
10. Enregistrer consommation, retour et rebut.
11. Saisir et approuver les présences.
12. Répartir une journée entre deux projets sans dépasser 1 unité.
13. Générer la paie et payer partiellement.
14. Enregistrer carburant et maintenance.
15. Émettre une facture d'acompte et recevoir un paiement partiel.
16. Créer un rapport quotidien et un contrôle qualité.
17. Clôturer le projet après contrôles.
18. Vérifier marge, stock, dettes, créances et trésorerie.
19. Exporter PDF et Excel.
20. Sauvegarder, restaurer sur copie et comparer les données.

Attendu : aucun double comptage, aucun stock incohérent, aucun paiement supérieur au dû sans justification, traçabilité de chaque montant et quantité.

## 12.3 Critères de qualité

- Aucune erreur critique non résolue.
- Aucun test de sécurité critique échoué.
- Aucune perte de données lors des tests de mise à jour/restauration.
- Aucun montant financier calculé en flottant non maîtrisé.
- Aucun mouvement de stock sans référence.
- Aucune opération clôturée modifiable silencieusement.
- Interface complète en français.
- Application utilisable sans terminal.
- Utilisation mémoire compatible avec le PC de référence, mesurée et documentée.
- Performance mesurée sur données réalistes, pas uniquement base vide.

---

# 13. Plan de construction par phases — approbation obligatoire

**L'agent travaille une seule phase à la fois.** À la fin de chaque phase, il s'arrête et demande l'autorisation. Une approbation ne vaut que pour la phase suivante annoncée.

## Phase 0 — Audit, cadrage et preuve de démarrage

Objectifs : inspecter dépôt, branches, commits, fichiers et workflows ; identifier le code antérieur réutilisable ; vérifier environnement de build, dépendances, versions et licences ; confirmer l'architecture ; lister risques et décisions.

Livrables :
- docs/PHASE-0-AUDIT.md
- docs/DECISIONS.md
- diagramme d'architecture confirmé ;
- matrice exigences / code existant / statut ;
- plan de risques.

Acceptation : dépôt et historique vérifiés ; aucune donnée ou branche écrasée ; dépendances identifiées ; architecture expliquée ; points à valider listés.

**Arrêt : demander l'accord pour Phase 1.**

## Phase 1 — Fondations, structure, design system et base locale

Objectifs : initialiser/assainir TypeScript, Electron, React et Vite ; définir IPC sécurisé et contrats ; configurer SQLite, migrations, repositories ; logs, erreurs et paramètres ; navigation française, composants communs et thèmes ; tests automatiques et CI.

Livrables : application démarrable, navigation française, base et migrations, UI de base, tests et CI.

Acceptation : démarrage dev et production ; fermeture propre ; migration initiale ; contraintes SQLite ; IPC rejette entrées invalides ; aucun accès Node direct depuis React.

**Arrêt : demander l'accord pour Phase 2.**

## Phase 2 — Authentification, sécurité et cycle de vie des données

Objectifs : compte unique, login/logout, changement/récupération, limitation tentatives, audit, chemins de données, sauvegarde/restauration, sécurité Electron.

Acceptation : impossible de créer un second compte ; secrets jamais stockés en clair ; verrouillage testé ; récupération préserve les données ; backup/restore DB + pièces jointes testé ; audit sans fuite de secret.

**Arrêt : demander l'accord pour Phase 3.**

## Phase 3 — Référentiels, clients, fournisseurs et documents de base

Objectifs : clients, contacts, fournisseurs, CRUD/archivage/historique/recherche, pièces jointes, paramètres entreprise, numérotation et modèles initiaux.

Acceptation : création/modification/archivage ; codes uniques ; recherche/filtres ; pièces jointes retrouvables ; export/impression de base.

**Arrêt : demander l'accord pour Phase 4.**

## Phase 4 — Employés, équipes, présence et paie

Objectifs : dossiers et contrats employés, équipes et affectations datées, présence journalière, allocations projet, paie journalière/mensuelle, avances/prêts/primes/retenues/paiements, clôture et ajustements.

Acceptation : calcul jour/demi-journée ; somme allocations <= 1 ; tarif historique respecté ; absence/repos/congé différenciés ; paiement partiel correct ; aucun double coût salarial ; période clôturée protégée.

**Arrêt : demander l'accord pour Phase 5.**

## Phase 5 — Catalogue, devis, contrats et projets

Objectifs : prestations, devis multi-lignes/versionnés, approbation/contrat, projets, tâches, planning, affectations, coûts prévus et journal quotidien.

Acceptation : V1 conservée après V2 ; calculs contrôlés ; projet non approuvé sans justification ; tâches et affectations historisées ; journal réutilise les données existantes.

**Arrêt : demander l'accord pour Phase 6.**

## Phase 6 — Stocks, entrepôts, achats et réceptions

Objectifs : articles, unités/conversions, entrepôts, lots/péremption, mouvements/transferts/réservations/inventaires, demandes d'achat, comparaison, commandes, réceptions, retours, pertes et quarantaine ; coût moyen pondéré après validation.

Acceptation : stock négatif interdit sans dérogation ; transfert équilibré ; réception partielle ; retour corrige stock ; mouvements immuables ; coût projet basé sur consommation et non sur commande seule.

**Arrêt : demander l'accord pour Phase 7.**

## Phase 7 — Parc, maintenance, finances et facturation

Objectifs : véhicules, équipements, réservations, maintenance, factures clients/fournisseurs, caisses, banques, dépenses, encaissements, paiements, transferts, rapprochement, dettes, créances et rentabilité projet.

Acceptation : pas de double paiement ; transfert neutre en revenu/dépense ; facture séparée de l'encaissement ; coût projet sans doublon ; conflits d'équipement détectés ; soldes cohérents.

**Arrêt : demander l'accord pour Phase 8.**

## Phase 8 — QHSE, rapports, exports et tableau de bord

Objectifs : contrôles qualité, non-conformités, incidents, EPI, rapports PDF/Excel, dashboard, alertes déterministes et recherche globale.

Acceptation : rapports reliés aux sources ; exports réels et lisibles ; KPI ouvrent les détails ; alertes vérifiables ; aucun indicateur inventé.

**Arrêt : demander l'accord pour Phase 9.**

## Phase 9 — Intégration, performance, sécurité et fiabilité

Objectifs : E2E, migrations, restauration, revue sécurité/dépendances, performance sur PC modeste, audit doublons/suppressions et corrections transversales.

Acceptation : scénario E2E réussi ; aucune anomalie critique ; restauration démontrée ; échec contrôlé documenté ; mémoire/temps mesurés ; rapport qualité.

**Arrêt : demander l'accord pour Phase 10.**

## Phase 10 — Finition UI, installateur, mise à jour et version candidate

Objectifs : logo/icône, thèmes, animations, NSIS, raccourcis, désinstallation, About, GitHub Actions, Releases, mise à jour, protection données et test Windows 11 propre.

Acceptation : installation sans Node/Python ; lancement Bureau/Menu Démarrer ; désinstallation sans perte involontaire ; mise à jour conserve compte/base/documents ; échec géré ; Defender/SmartScreen non désactivés ; release candidate seulement après accord.

**Arrêt : demander l'accord pour Phase 11.**

## Phase 11 — Recette utilisateur et décision de lancement 1.0

Objectifs : base vierge production, guide français, configuration réelle avec utilisateur, validation comptable des paramètres, recette finale, limites et support.

Livrables : USER-GUIDE-FR.md, RELEASE-NOTES.md, KNOWN-LIMITATIONS.md, rapport de recette et installateur final.

Ne pas annoncer IDEAL 1.0 prêt en production avant satisfaction des critères bloquants et autorisation explicite de publication.

---

# 14. Rapport obligatoire à la fin de chaque phase

L'agent produit le rapport suivant :

~~~text
PHASE : [numéro et nom]
STATUT : Réussie / Partielle / Bloquée

1. Objectifs prévus
2. Travail réellement effectué
3. Fichiers créés/modifiés
4. Changements DB et migrations
5. Tests exécutés (commande exacte)
6. Résultats : réussis / échoués / ignorés
7. Captures ou preuves utiles
8. Bugs restants et gravité
9. Risques et limites
10. Améliorations découvertes
11. Décisions nécessitant l'utilisateur
12. Commit SHA et branche
13. Instructions de vérification

QUESTION FINALE :
« La phase [N] est terminée selon les critères ci-dessus.
Autorisez-vous le démarrage de la phase [N+1] ? »
~~~

Si la phase est partielle ou bloquée, ne pas demander de passer à la suivante : expliquer les blocages et proposer un plan de correction.

---

# 15. Git et discipline de livraison

- main contient uniquement les versions stables validées.
- Branche de travail par phase ou lot cohérent, ex. phase/01-foundation.
- Commits petits, descriptifs et vérifiables.
- Jamais de force-push.
- Ne jamais supprimer une branche de l'utilisateur.
- Pull Request pour revue des phases importantes.
- Migrations relues comme du code critique.
- CI exécute lint, typecheck, tests et build.
- Ne fusionner aucune phase avant tests verts et approbation utilisateur.
- Releases taguées en version sémantique.
- Builds expérimentaux jamais proposés comme mise à jour stable.

---

# 16. Registre des décisions finales

| Sujet | Décision |
|---|---|
| Nom | IDEAL |
| Interface | Français uniquement |
| Utilisation | Windows local, hors ligne |
| Connexion | Un compte partagé unique |
| IA | Aucune |
| Devise | DZD par défaut |
| Base | SQLite locale |
| Architecture recommandée | Electron + React + TypeScript + IPC typé + services + SQLite |
| Serveur Express local | Non par défaut ; justification nécessaire s'il est conservé |
| Stockage fichiers | Hors du dossier d'installation |
| Présence | Unités de jour ; journée = 1, demi-journée = 0,5 par défaut |
| Paie | Journalière ou mensuelle fixe |
| Calendrier | Dimanche–jeudi par défaut, configurable |
| Répartition projet | Somme des fractions quotidiennes <= 1 |
| Stock | Mouvements traçables, stock négatif interdit par défaut |
| Coût stock | Coût moyen pondéré proposé, validation comptable |
| Coût projet | Main-d'œuvre affectée + matériaux consommés + coûts directs justifiés |
| Finances | Gestion administrative MVP ; comptabilité légale complète hors périmètre |
| Documents | PDF et vrais fichiers Excel/Word selon besoins |
| Sauvegarde | Base + pièces jointes, ensemble cohérent |
| Mise à jour | GitHub Releases stables seulement |
| Signature Windows | Certificat fiable si disponible ; aucune fausse signature |
| Design | Bleu/blanc/gris, clair/sombre, animations légères |
| Performance | Priorité aux PC modestes |
| Phases | Une phase à la fois, approbation obligatoire entre phases |

## 16.1 Valeurs à fournir par l'entreprise

Ne pas inventer : raison sociale, logo officiel, adresse, téléphone, identifiants ; employés et contrats réels ; équipes et responsables ; clients et fournisseurs ; soldes d'ouverture ; inventaire initial ; tarifs journaliers et salaires ; prix de prestations et marges ; conditions contractuelles ; TVA, impôts, cotisations et règles sociales ; plan comptable et méthodes demandées par le comptable.

Créer un assistant d'initialisation pour saisir/importer ces données plus tard. L'application doit pouvoir démarrer avec une base vierge.

## 16.2 Validation avec un comptable algérien

Avant usage comme document légal : fiscalité en vigueur, TVA par catégorie, facturation et mentions obligatoires, paie, CNAS/CASNOS selon situation, retenues, congés, clôture annuelle, immobilisations, valorisation des stocks et plan comptable.

Les paramètres doivent être datés et historisés afin qu'une modification future ne réécrive pas les périodes clôturées.

---

# 17. Définition de « terminé »

IDEAL MVP 1.0 est prêt uniquement lorsque :

- tous les modules MVP sont implémentés et reliés ;
- les parcours critiques passent ;
- aucune anomalie critique ou élevée non acceptée n'est ouverte ;
- montants, stocks, présences, paies et paiements sont cohérents ;
- sauvegardes restaurées avec succès ;
- migrations testées ;
- application fonctionne sur Windows 11 sans outils de développement ;
- installation, mise à jour et conservation des données démontrées ;
- documents et exports exacts et lisibles ;
- interface française ;
- informations légales validées par professionnels compétents ;
- utilisateur a effectué la recette et autorisé la publication.

**Instruction finale : commence par la Phase 0 uniquement. Lis intégralement ce document, inspecte le dépôt et établis les preuves. N'implémente pas toutes les phases d'un seul coup. À chaque point d'arrêt, attends l'autorisation explicite de l'utilisateur avant de continuer.**
