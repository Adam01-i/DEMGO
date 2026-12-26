# DemGo

DemGo est une application de mobilité conçue pour les étudiants au Sénégal. Elle réunit le covoiturage entre villes et les courses à la demande dans une interface commune pour les étudiants, les chauffeurs et l’équipe d’administration.

## Découvrir les interfaces

Les planches ci-dessous présentent les parcours principaux de l’application. Ce sont des captures de démonstration réalisées avec des données de test.

### Comptes et administration

![Planches mobiles DemGo montrant huit écrans : connexion, inscription avec acceptation des conditions, mot de passe oublié, tableau de bord administrateur, liste des comptes, compte suspendu, génération d’un mot de passe temporaire et supervision d’un trajet](docs/captures/planche-1-comptes-et-admin.png)

Cette planche présente les écrans d’accès à DemGo et les outils destinés à l’équipe d’administration.

- **Connexion :** l’utilisateur saisit son numéro de téléphone et son mot de passe, puis accède à l’application avec le bouton « Se connecter ». La page propose également l’inscription et rappelle les options de transport interurbain.
- **Inscription :** un nouvel utilisateur choisit son rôle entre étudiant et chauffeur, renseigne son nom complet, son téléphone et son mot de passe, puis confirme les deux mots de passe. Une case obligatoire permet d’accepter les conditions d’utilisation et la politique de confidentialité.
- **Mot de passe oublié :** une boîte de dialogue explique qu’un nouveau mot de passe temporaire sera envoyé après vérification du numéro de téléphone. Cette vérification est utilisée pour maintenir la sécurité du compte.
- **Tableau de bord admin :** les indicateurs donnent une vue globale des utilisateurs, des véhicules à vérifier, des trajets programmés, des courses en cours, des trajets terminés ou annulés, ainsi que des réservations confirmées ou annulées.
- **Gestion des comptes :** l’administrateur recherche des utilisateurs par nom ou numéro, filtre entre chauffeurs, étudiants, nouveaux comptes, comptes vérifiés ou suspendus, puis appelle, vérifie ou suspend un profil.
- **Compte suspendu :** le détail indique le motif de suspension, sa date et son effet sur la conduite. Il permet de réactiver le compte, de réinitialiser son mot de passe ou de consulter son profil public.
- **Mot de passe temporaire :** l’écran fournit un nouveau mot de passe alphanumérique généré pour l’utilisateur. Il permet de le copier et indique que le mot de passe doit être remplacé après la prochaine connexion.
- **Supervision d’un trajet :** l’administration consulte le conducteur, les passagers, les places réservées, les informations de paiement, les horaires et les lieux de prise en charge. Elle peut appeler ou contacter les personnes concernées, démarrer ou annuler le trajet.

### Covoiturage côté étudiant

![Planches mobiles DemGo illustrant huit écrans étudiants : recherche de trajet, résultats Dakar-Thiès, réservation, récapitulatif de réservation, messagerie, création d’une demande de trajet, correspondance trouvée et suivi des demandes](docs/captures/planche-2-covoiturage-etudiant.png)

Cette planche décrit l’ensemble du parcours d’un étudiant qui cherche un covoiturage.

- **Recherche :** l’utilisateur sélectionne une ville de départ, une destination, une date et indique lorsqu’il souhaite voir tous les trajets. Des trajets proches sont aussi suggérés directement depuis l’écran d’accueil.
- **Résultats :** une liste présente les trajets Dakar-Thiès avec les heures de départ, les conducteurs, les places disponibles et le prix. Chaque résultat est accompagné d’un indicateur de disponibilité afin d’aider au choix.
- **Détail du trajet :** avant réservation, l’étudiant retrouve le point de rendez-vous, les lieux de départ et d’arrivée, la durée estimée, le conducteur vérifié, le véhicule et sa capacité.
- **Réservation :** l’étudiant choisit le nombre de places, consulte le montant total et voit l’avantage du paiement en espèces directement au chauffeur. Il peut ensuite confirmer la réservation.
- **Ma réservation :** l’écran récapitule le prix, le paiement, l’état de la réservation, les coordonnées du chauffeur, le véhicule, le paiement attendu et les actions pour appeler ou joindre le conducteur via WhatsApp.
- **Messagerie :** les échanges entre l’étudiant et le chauffeur sont présentés sous forme de conversation liée au trajet, avec indication des heures d’envoi et des accusés de lecture.
- **Demande de trajet :** si aucun trajet ne correspond exactement aux besoins, l’étudiant saisit ses villes de départ et d’arrivée, sa date et le nombre de places souhaitées, puis publie sa demande.
- **Trajet trouvé :** la demande peut recevoir une proposition précise. DemGo affiche l’itinéraire proposé, la date, le nombre de places disponibles, le conducteur, le prix et les actions pour réserver ou annuler.
- **Mes demandes :** l’étudiant distingue les demandes réservées des demandes encore en attente, consulte leur destination et leur nombre de places, puis peut ouvrir les détails ou annuler une demande.

### Covoiturage côté chauffeur

![Planches mobiles DemGo illustrant huit écrans chauffeur : liste des trajets, publication, récapitulatif avant publication, détails des passagers, messagerie, annonce de retard, parc automobile et ajout d’un véhicule](docs/captures/planche-3-covoiturage-chauffeur.png)

Cette planche détaille les opérations disponibles aux chauffeurs depuis leur espace mobile.

- **Mes trajets :** l’écran distingue les trajets à venir et l’historique. Pour chaque trajet, DemGo affiche l’horaire, les villes, le véhicule, le prix, les places réservées et leur état.
- **Publier un trajet :** le chauffeur sélectionne son véhicule, les villes de départ et d’arrivée, les points précis de prise en charge et de dépôt, puis la date et l’heure.
- **Récapitulatif :** avant publication, l’application vérifie que l’heure de départ respecte le délai minimum, calcule le gain estimé à partir du prix par place et du nombre de places proposées, puis affiche un résumé complet de l’itinéraire.
- **Gestion des passagers :** l’écran du trajet centralise les réservations confirmées ou en attente. Pour chaque passager, le chauffeur voit les places réservées, le paiement, le téléphone et les actions d’appel ou WhatsApp.
- **Messagerie aux passagers :** le chauffeur échange avec les voyageurs depuis une conversation liée au trajet. Il peut confirmer les lieux de rendez-vous et prévenir de son heure d’arrivée.
- **Signalement d’un retard :** le chauffeur peut ajouter un délai d’un quart d’heure, quarante-cinq minutes, une heure ou plus. Il saisit une nouvelle heure de départ et un motif facultatif afin d’informer automatiquement les passagers.
- **Mes véhicules :** le chauffeur consulte ses voitures et véhicules déjà ajoutés, leurs informations d’immatriculation, leur nombre de places et leur statut de vérification ou d’attente de validation.
- **Ajout d’un véhicule :** un formulaire permet de choisir le type de véhicule, la marque, le modèle, la plaque, le nombre de places et des informations complémentaires. L’inscription est soumise à la vérification de DemGo avant utilisation.

### Courses à la demande

![Planches mobiles DemGo illustrant huit écrans de course : carte d’accueil, estimation du prix, recherche d’un chauffeur, demande reçue, arrivée du chauffeur, course en cours, encaissement et fin de course avec note](docs/captures/planche-4-courses-a-la-demande.png)

Cette planche présente le parcours complet d’une course à la demande, du choix de la destination jusqu’à la notation du chauffeur.

- **Accueil Course :** l’étudiant voit sa position sur une carte OpenStreetMap et choisit son lieu de départ puis sa destination. La carte offre aussi les boutons habituels de centrage et d’accès aux courses.
- **Estimation du prix :** DemGo affiche l’itinéraire, la distance, la durée estimée, le prix calculé et le nombre de chauffeurs disponibles. Un paiement en espèces est prévu directement auprès du conducteur.
- **Recherche d’un chauffeur :** après confirmation de la demande, l’écran utilise un minuteur et indique que les chauffeurs proches reçoivent la course. L’étudiant peut toujours consulter son départ et sa destination ou annuler sa commande.
- **Demande reçue par le chauffeur :** le chauffeur visualise la course sur une carte, son montant, sa distance, son origine, sa destination et les informations du client. Il peut ignorer ou accepter la demande dans le temps imparti.
- **Chauffeur en route :** une fois accepté, le trajet est affiché côté chauffeur avec l’emplacement du client, son itinéraire, sa distance restante, son véhicule et ses options d’appel ou WhatsApp. L’étudiant reçoit ensuite l’arrivée du chauffeur.
- **Course en cours :** l’application affiche une estimation mise à jour de l’heure d’arrivée, le conducteur, le véhicule, les lieux, le prix et les moyens de contact jusqu’à la destination.
- **Encaissement :** à l’arrivée, l’écran « Course terminée » confirme le montant et demande au conducteur d’encaisser le paiement en espèces auprès de l’étudiant. Le paiement reste en attente jusqu’à validation.
- **Fin de course et note :** l’étudiant voit le trajet terminé, le prix payé, le nom du chauffeur et peut attribuer une note de une à cinq étoiles. Une appréciation textuelle facultative complète la notation avant l’envoi.

Les cartes utilisent les données © [OpenStreetMap](https://www.openstreetmap.org/copyright).
