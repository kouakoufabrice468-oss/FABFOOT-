Game Design Document (GDD) — FABFOOT 1v1
Spécifications de conception et de production pour jeu mobile multijoueur synchrone en arène.
1. Vision & Positionnement du Produit
Concept : Jeu de football arcade multijoueur en temps réel centré sur des duels 1v1 (tirs au but et coups francs tactiques) optimisé pour iOS et Android.
Proposition de valeur : Sessions de jeu ultra-dynamiques de 90 à 120 secondes au format portrait, manipulables d'une seule main. Le titre condense l'adrénaline et la tension compétitive des grands moments de football sans la complexité logistique des simulations 11v11 sur mobile.
Public cible : Joueurs mobiles occasionnels et compétitifs (15–35 ans), ciblant en priorité l'Afrique, l'Europe et l'Amérique latine, engagés dans des sessions courtes en mobilité ou lors de temps d'attente quotidiens.
Objectif business : Modèle Free-to-Play orienté vers une rentabilité scalable pour équipe restreinte, fondé sur une double économie virtuelle saine, des publicités récompensées non intrusives, des achats intégrés (IAP) et un système d'abonnement / Pass de Saison.
2. Boucle de Jeu (Core Gameplay Loop)
La structure de jeu repose sur un cycle court d'engagement en 4 étapes interconnectées :

Mise & Matchmaking (10 sec) : Le joueur sélectionne son arène selon sa bankroll (ex. : Arène Débutant à 100 pièces, Arène Pro à 500 pièces, Arène Élite à 2 500 pièces). L'algorithme ELO le met en relation instantanée avec un adversaire aux compétences équivalentes.
Duel 1v1 en 5 tirs (90 sec) : Confrontation asymétrique alternée.
Phase Offensive : Le joueur tire en effectuant un glissé de doigt (flick), modulant puissance, orientation et trajectoire brossée (effet Magnus).
Phase Défensive : Le joueur anticipe le tir adverse et effectue un balayage réactif pour déclencher le plongeon dynamique de son gardien.
Récompense & Progression (15 sec) : Le vainqueur remporte la cagnotte (soit deux fois la mise déduite de 5 % de taxe d'arène afin de contrôler l'inflation monétaire), gagne des points de trophées pour gravir les ligues, et débloque des points pour son Pass de Saison.
Amélioration & Rétention : Réinvestissement immédiat des devises collectées pour perfectionner l'inventaire (précision des ballons, vitesse de plongeon des gardiens, cosmétiques de stades), créant une incitation instantanée à relancer une session.
3. Système Économique & Monétisation (Génération de Revenus)
L'écosystème repose sur une séparation claire entre deux monnaies : les Pièces d'or (monnaie soft d'usage courant obtenue par le jeu) et les Gemmes (monnaie hard acquise par paliers de paiement ou récompenses majeures).

Source de revenus
Mécanique dans le jeu
Prix / Rendement estimé
Impact rétention
Publicités récompensées (AdMob / Unity Ads)
Doubler les gains de fin de match, ouvrir un coffre plus vite ou débloquer +100 pièces de sauvetage en cas de solde nul.
eCPM : 5 $ à 18 $ (selon zone géographique)
Très fort : supprime la frustration sans bloquer la progression.
Achats Intégrés (IAP) — Packs de Gemmes
Monnaie premium dédiée aux coffres à taux de drop élevé, aux ballons légendaires et aux améliorations immédiates.
Paliers standards : 1,99 $, 4,99 $, 9,99 $, 24,99 $
Moyen à fort : cible les utilisateurs compétitifs réguliers.
Pass de Saison Mensuel (Battle Pass)
Deux parcours d'XP (Gratuit vs Pro) débloquant stades, célébrations exclusives et multiplicateurs de monnaie.
4,99 $ par mois
Majeur : maximise l'engagement quotidien sur des cycles de 30 jours.
Abonnement Club VIP
Suppression totale des interstitiels non désirés, coffre VIP quotidien et bonus de pièces passif.
2,99 $ / semaine ou 7,99 $ / mois
Stabilise le revenu récurrent (MRR) et fidélise les joueurs centraux.


Conformité App Store & Google Play : L'intégralité du système de mise fonctionne exclusivement à partir de biens virtuels fermés sans valeur fiduciaire réelle hors de l'application. Aucune conversion de pièces virtuelles vers de l'argent réel n'est autorisée, garantissant la conformité avec les directives sur les jeux d'argent et dispensant le projet de licences de paris sportifs ou d'agréments de casino.
4. Architecture Technique & Stack Recommandée
La sélection logicielle optimise les coûts de démarrage tout en garantissant une montée en charge automatique et une sécurité stricte des transactions.

Composant
Technologie recommandée
Rôle dans le jeu
Coût au démarrage
Moteur de jeu
Unity (C#)
Client de jeu unifié iOS & Android, gestion de la physique 3D légère, UI réactive.
0 $ (licence gratuite jusqu'à 200 000 $ de CA annuel).
Multijoueur Temps Réel
Photon Fusion ou Unity Netcode
Synchronisation des tirs, état du gardien à latence réduite (< 80 ms) avec validation serveur.
Gratuit jusqu'à 20 utilisateurs simultanés (CCU), puis ~95 $/mois.
Backend & Base de Données
Microsoft PlayFab ou Firebase
Profils utilisateurs, inventaire d'items, classements globaux, validation sécurisée des IAP.
Palier gratuit généreux jusqu'à 100 000 joueurs enregistrés.
Monétisation & Analytics
Unity LevelPlay (ironSource) + Firebase Analytics
Cascade publicitaire optimisée (eCPM) et suivi analytique des cohortes (D1, D7, D30).
Gratuit (rémunération sur commissions publicitaires).

5. Écrans Clés & Expérience Utilisateur (UI/UX)
Écran d'Accueil (Lobby) : Interface épurée avec bandeau supérieur affichant l'énergie, les pièces et les gemmes. Accès direct au sélecteur d'arène à défilement horizontal, raccourci pour visionner une vidéo publicitaire d'or gratuit, bannière d'avancement du Pass de Saison et bouton central imposant « Jouer 1v1 ».
Écran de Matchmaking : Temps de chargement masqué par une animation de recherche dynamique (3 à 5 secondes maximum) confrontant les cartes des deux rivaux : pseudo, drapeau national, nombre de trophées et pourcentage de victoires récentes.
Écran de Match (Arène) : Caméra immersive positionnée à la troisième personne derrière le tireur. Guide visuel discret pour la trajectoire brossée, tableau de scores minimaliste fixé en haut de l'écran avec 5 indicateurs d'état par joueur, retour haptique à l'impact et environnement sonore réactif (chants de supporters, impact des poteaux).
Écran de Fin de Match : Écran de célébration affichant le score final, l'actualisation des trophées gagnés/perdus, un bouton d'action prioritaire « Doubler mes pièces (Vidéo) » et une commande « Revanche immédiate » relançant un match si l'adversaire accepte.
Boutique & Vestiaire : Présentation interactive du vestiaire 3D. Fiches techniques détaillant les ballons selon trois métriques (Puissance, Effet, Précision), personnalisation cosmétique des gants du gardien et rayonnage des packs de devises et abonnements VIP.
6. Feuille de Route de Production (Plan sur 12 Semaines)
Phase 1 — Pré-production & Maquettes (Semaines 1–2) :
Rédaction technique finale des courbes de tir et formules d'amorti.
Wireframes complets et maquettes graphiques sous Figma.
Création des modèles 3D low-poly (arènes, ballons, rigs d'animation du gardien).
Phase 2 — Core Gameplay & IA (Semaines 3–5) :
Implémentation du système de trajectoire balistique et gestion de l'effet Magnus sous Unity.
Intégration du système tactile de plongeon du gardien avec interpolation des animations.
Développement d'un bot d'entraînement local (IA) pour combler le matchmaking initial.
Phase 3 — Multijoueur, Backend & Boutique (Semaines 6–9) :
Intégration du SDK multijoueur synchrone (Photon Fusion / Netcode) avec logique anti-triche.
Connexion PlayFab pour la sauvegarde cloud, l'inventaire et les tables de classements.
Implémentation de la médiation publicitaire LevelPlay et des flux d'achats StoreKit / Google Play Billing.
Phase 4 — Tests & Soft Launch (Semaines 10–12) :
Déploiement en test fermé (Google Play Console et TestFlight) pour tests de résistance réseau.
Soft Launch restreint sur 2 à 3 territoires pilotes (ex. : Philippines, Colombie, Sénégal).
Mesure des métriques de base, calibrage des prix du Store et résolutions des bugs de latence avant sortie globale.
7. Budget Prévisionnel & Indicateurs Clés (KPIs)
Budget Prévisionnel Minimal (Indépendant / Petite Équipe)
Compte Développeur Google Play : 25 $ (paiement unique à vie).
Compte Développeur Apple : 99 $ / an.
Infrastructure cloud & serveurs : 0 $ à 150 $ / mois durant la phase de lancement grâce aux paliers gratuits de Firebase, PlayFab et Photon.
Dépenses marketing initiales : Allocation flexible selon les premiers résultats d'acquisition organique (ASO) et partenariats communautaires ciblés.
Indicateurs Clés de Performance (KPIs) à surveiller
Rétention Jour 1 (D1) : Cible > 35 % (validation de la fluidité et du plaisir immédiat de la boucle de tir).
Rétention Jour 7 (D7) : Cible > 12 % (validation de la progression par les coffres et de l'équilibrage des arènes).
Rétention Jour 30 (D30) : Cible > 4 % (santé de long terme du Pass de Saison et du système de ligues).
ARPDAU (Average Revenue Per Daily Active User) : Cible > 0,08 $ (agrégation optimisée entre publicités récompensées et achats intégrés).
Taux de conversion payeur : Cible > 2 % de la base totale d'utilisateurs actifs convertis sur un achat intégré ou le Pass Pro.

