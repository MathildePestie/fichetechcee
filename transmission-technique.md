# Fiche de Transmission Technique

## 1. Informations générales
**Projet :** Application de gestion des fiches techniques  
**Version :** 1.0  
**Date de livraison :** 8 novembre 2025  
**Réalisé par :** Mathilde Pestie  
**Contact technique :** mathilde.pestie@gmail.com

---

## 2. Hébergement et domaine
**Hébergeur :** Hostinger  
**Compte actuel :** Compte personnel de Mathilde Pestie  
**Accès :** Transfert recommandé vers un compte de l’entreprise  
**Nom de domaine :** fichetechcee.fr  
**Type d’hébergement :** WordPress (PHP / MySQL)  
**Sauvegardes :** Automatiques (quotidiennes)

### Transfert conseillé
- Créer un compte Hostinger au nom de l’entreprise.  
- Transférer le site existant (fichiers + base de données).  
- Mettre à jour les coordonnées de facturation dans le panneau d’administration.

---

## 3. Plugins et licences
### Formidable Pro
- **Statut :** Licence active jusqu’au 30 juin 2026  
- **Titulaire :** Mathilde Pestie  
- **Type :** 1 site / usage professionnel  
- **Prix annuel :** ~300 €  
- **Transfert :** Possible sur demande du support Formidable avec l’adresse mail du nouveau titulaire.  
- **Recommandation :** créer un compte Formidable au nom de l’entreprise avant la date d’expiration pour renouveler la licence.

---

## 4. Structure technique du site
- **CMS :** WordPress  
- **Langages utilisés :** PHP, HTML, CSS  
- **PDF Generator :** Dompdf intégré dans le template PHP personnalisé  
- **Gestion du formulaire :** Plugin Formidable avec logiques conditionnelles et stockage en base  
- **Fonctionnalités principales :**
  - Création de fiches techniques via formulaire Formidable  
  - Génération automatique de PDF normalisés  
  - Mode hors-ligne (Formidable Views + stockage différé)  
  - Envoi automatique de mail après création de fiche  
  - Gestion des droits utilisateurs (techniciens / administrateurs)

---

## 5. Sauvegarde et maintenance
- Sauvegardes automatiques Hostinger actives  
- Export manuel recommandé (BDD + fichiers) une fois par mois  
- Surveillez les mises à jour des plugins Formidable et Dompdf  
- Test de génération PDF conseillé après chaque mise à jour majeure

---

## 6. Authentification et sécurité
- Utilisateurs créés via le back-office WordPress  
- Accès restreint par rôle (techniciens ne peuvent pas modifier ni supprimer les fiches)  
- Mot de passe administrateur fort recommandé  
- Sauvegarde de la clé d’accès WordPress (.htaccess et wp-config.php sécurisés)

---

## 7. Évolutions possibles
- Ajout d’un module de statistiques d’utilisation  
- Interface d’administration dédiée pour la gestion des techniciens  
- Optimisation des images (taille, compression)  
- Migration future vers une PWA complète si besoin d’un vrai mode hors-ligne

---

## 8. Transmission finale
L’ensemble du projet (WordPress, Formidable, scripts PDF et base de données) est livré en état de fonctionnement complet à la date du 8 novembre 2025.  
Aucune dépendance externe n’est requise pour le fonctionnement hors connexion hormis la licence Formidable.

---

### Fin de la fiche de transmission technique
