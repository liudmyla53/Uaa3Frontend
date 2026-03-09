# Dev-UAA3 - Frontend
# Analyse des demandes client et Impacts techniques
Demande	Statut	Impact Technique / Justification
1. Doublons de réservation	Corrigé	Modification de la logique de validation dans le Backend. L'impact est situé au niveau de la couche Repository/Service pour assurer l'intégrité des données en base.
2. Bug d'annulation (Écran blanc)	Corrigé	Correction de la gestion des promesses et de la réponse API (204 No Content) dans le Frontend. Impact sur la stabilité du cycle de vie des composants React.
3. Confirmation par e-mail	En attente	Nécessite l'intégration d'un service SMTP ou d'une API tierce (SendGrid/Mailjet). Bloomage technique : manque de serveurs de messagerie configurés.
4. Application Mobile	Hors périmètre	Demande irréaliste pour un délai d'une semaine. Nécessite une transition vers React Native ou une solution PWA, ce qui implique un nouveau cycle de développement complet.