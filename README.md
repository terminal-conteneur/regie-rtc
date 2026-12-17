# 🚢 RTC - Régie du Terminal à Conteneurs
### Port de Douala - Innover . Moderniser . Développer

![Logo RTC](logo.png)

Application web de gestion de flotte pour le Terminal à Conteneurs du Port de Douala.

**Lien de l'application :** https://TON-NOM.github.io/regie-rtc/
> Remplace TON-NOM par ton nom d'utilisateur GitHub après publication

---

## 👷 Pour les Conducteurs - Sans mot de passe

1. Ouvrir le lien sur le téléphone
2. Cliquer sur **JE SUIS CONDUCTEUR**
3. Choisir sa catégorie :
      - 🚜 **ENGINS** : Reach Stacker, RTG, STS, Tracteur Terminal, Straddle Carrier - Compteur en **Heures moteur** + Moves
      - 🚗 **VÉHICULES** : Hilux Patrouille, Pickup Logistique, Berline Admin - Compteur en **Km**
      - 🚌 **BUS** : Bus Navette 30 places, Minibus - Compteur en **Km** + Passagers + Trajet
4. Faire **Prise de Service** le matin
5. Faire **Fin de Service** le soir
6. Signaler une **Panne** ou saisir le **Carburant**

## 🔐 Pour les Administrateurs - 4 Profils

| Profil | Droits |
| --- | --- |
| **DIRECTION** | Voit TOUT : Tableau de bord, Conducteurs, Engins, Pannes, Maintenances, Stats, Coûts carburant |
| **REGISSEUR** | Voit TOUT sauf les mots de passe des autres admins |
| **CHEF-PARC** | Tableau de bord, Engins, Pannes - **PAS de coûts carburant, PAS de Stats financières** |
| **ATELIER** | **Seulement** Pannes + Maintenances + Engins - **PAS de Conducteurs, PAS de Carburant, PAS de Stats** |

> ⚠️ Les mots de passe ne sont pas publiés ici pour des raisons de sécurité.
> Ils sont transmis en privé par la Direction à chaque admin sur WhatsApp.

## 🔧 Fonctionnalités

- ✅ 3 catégories séparées : ENGINS / VÉHICULES / BUS
- ✅ Alertes maintenance automatiques tous les **500h**
    - 🟢 Vert : OK
    - 🟠 Orange : Reste 50h ou moins
    - 🔴 Rouge : Maintenance dépassée - Engin **BLOQUÉ**
- ✅ Statistiques automatiques : **Hebdo / Mensuel / Annuel** par catégorie
- ✅ Gestion Pannes, Carburant, Conducteurs, Engins
- ✅ Export Excel (CSV)
- ✅ Logo RTC en fond d'écran sur toutes les pages
- ✅ Fonctionne sur téléphone, tablette et PC - Sans installation

## 📁 Fichiers du projet

| Fichier | Rôle |
| --- | --- |
| `index.html` | L'application complète |
| `logo.png` | Logo officiel RTC |
| `README.md` | Cette documentation |

## 🚀 Comment mettre à jour

1. Sur GitHub, cliquer sur `index.html` > Crayon **Edit**
2. Modifier le code
3. Cliquer sur **Commit changes**
4. La nouvelle version est en ligne en 30 secondes

## 📞 Support

Pour toute question, contacter la Direction RTC - Port de Douala.

---
© 2026 Régie du Terminal à Conteneurs - Port de Douala. Tous droits réservés.