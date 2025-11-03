# 💇‍♀️ Salon de Coiffure MD COLOR - Gestion des Clients

Application web complète de gestion de clientèle pour salon de coiffure avec système de fidélité intégré.

![Version](https://img.shields.io/badge/version-1.0-blue)
![License](https://img.shields.io/badge/license-MD%20COLOR-purple)

---

## 📋 Table des matières

- [Aperçu](#aperçu)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Technologies utilisées](#technologies-utilisées)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Structure des données](#structure-des-données)
- [Système de promotions](#système-de-promotions)
- [Sauvegarde et Export](#sauvegarde-et-export)
- [Configuration](#configuration)
- [Support](#support)
- [Auteur](#auteur)

---

## 🎯 Aperçu

Cette application permet aux salons de coiffure de gérer efficacement leur clientèle avec un système de fidélité automatisé. L'interface luxueuse et moderne offre une expérience utilisateur optimale avec des animations élégantes et un design responsive.

### Points forts

✨ **Interface élégante** : Design moderne avec effets de verre et animations fluides  
📊 **Statistiques en temps réel** : Vue d'ensemble complète de votre activité  
🎁 **Fidélité automatique** : Calcul automatique des promotions et réductions  
💾 **Sauvegarde locale** : Données stockées dans le navigateur (localStorage)  
📤 **Export/Import** : Sauvegardez et restaurez vos données en JSON  
🔍 **Recherche avancée** : Trouvez rapidement n'importe quel client  

---

## 🚀 Fonctionnalités principales

### 1. Gestion des clients

- **Ajout de clients** : Enregistrement avec nom, prénom, téléphone et montant
- **Modification** : Édition complète des informations client
- **Suppression** : Retrait sécurisé avec confirmation
- **Recherche** : Recherche instantanée par nom, prénom ou téléphone

### 2. Gestion des visites

- **Ajout de visites** : Enregistrement rapide avec montant
- **Historique complet** : Consultation de toutes les visites passées
- **Calcul automatique** : Mise à jour du total et du nombre de visites
- **Date et heure** : Horodatage précis de chaque visite

### 3. Système de fidélité

Le système applique automatiquement des promotions selon le nombre de visites :

| Visites | Promotion | Réduction |
|---------|-----------|-----------|
| 5 visites | 🎁 5ème visite | 50% de réduction |
| 10 visites | 🎉 10ème visite | 50% de réduction |
| 15 visites | 🌟 15ème visite | 100% GRATUIT |
| 20 visites | 💎 20ème visite | 50% de réduction |
| 25 visites | 👑 25ème visite | 100% GRATUIT |

### 4. Statistiques

- **Clients actifs** : Nombre total de clients enregistrés
- **Visites année** : Total des visites pour l'année en cours
- **Revenu année** : Chiffre d'affaires de l'année
- **Mise à jour automatique** : Statistiques calculées en temps réel

### 5. Export/Import de données

- **Export JSON** : Téléchargement complet de la base de données
- **Import JSON** : Restauration des données depuis un fichier
- **Format horodaté** : Fichiers nommés avec la date d'export
- **Sécurité** : Confirmation avant remplacement des données

---

## 🛠️ Technologies utilisées

- **HTML5** : Structure sémantique moderne
- **CSS3** : Animations avancées, gradients, backdrop-filter
- **JavaScript ES6+** : Logique applicative côté client
- **Bootstrap 5.3.0** : Framework CSS pour le responsive
- **LocalStorage API** : Persistance des données navigateur
- **File API** : Gestion des exports/imports JSON

### Bibliothèques externes

- Bootstrap 5.3.0 (CDN)
- Font Awesome (icônes)

---

## 📦 Installation

### Prérequis

- Un navigateur web moderne (Chrome, Firefox, Safari, Edge)
- Aucun serveur n'est requis (application 100% client-side)

### Étapes d'installation

1. **Téléchargez les fichiers**
   ```bash
   # Si vous avez Git installé
   git clone [URL_DU_REPOSITORY]
   ```

2. **Structure des fichiers**
   ```
   salon-md-color/
   ├── index.html          # Fichier principal
   ├── LOGO.png           # Logo du salon (favicon)
   ├── images/
   │   └── scissors.png   # Image pour animations
   └── README.md          # Ce fichier
   ```

3. **Ouvrez l'application**
   - Double-cliquez sur `index.html`
   - Ou ouvrez-le via votre navigateur

---

## 💡 Utilisation

### Première utilisation

1. **Ajouter votre premier client**
   - Remplissez le formulaire "Ajouter un nouveau client"
   - Cliquez sur "➕ Ajouter"

2. **Enregistrer une visite**
   - Cliquez sur "➕ Nouvelle visite" dans la carte du client
   - Entrez le montant
   - Validez

3. **Consulter les statistiques**
   - Les statistiques se mettent à jour automatiquement
   - Année en cours affichée dynamiquement

### Fonctionnalités avancées

#### Recherche de clients
```
Tapez dans le champ "Rechercher un client..."
→ Résultats instantanés par nom, prénom ou téléphone
```

#### Export de données
```
1. Cliquez sur "📤 Exporter les données"
2. Un fichier JSON sera téléchargé
3. Format: Liste-des-clients-ndcolor-YYYY-MM-DD.json
```

#### Import de données
```
1. Cliquez sur "📥 Importer des données"
2. Sélectionnez un fichier JSON valide
3. Confirmez le remplacement
```

#### Gestion des animations
```
Bouton "⏸️ Mettre en pause les animations"
→ Active/désactive les effets visuels
→ Améliore les performances sur appareils lents
```

---

## 📊 Structure des données

### Format de stockage

Les données sont stockées dans `localStorage` au format JSON :

```javascript
{
  "version": "1.0",
  "exportDate": "2025-11-02T12:00:00.000Z",
  "clients": [
    {
      "id": 1730545200000,
      "nom": "Dupont",
      "prenom": "Marie",
      "tel": "0601020304",
      "montant": 450.00,
      "visites": 12,
      "historique": [
        {
          "date": "2025-11-02T10:30:00.000Z",
          "montant": 35.00
        }
      ],
      "promotions": [
        {
          "texte": "🎁 5ème visite : -50% !",
          "montant": 17.50
        }
      ]
    }
  ]
}
```

### Clés localStorage

- `clientsData` : Tableau principal des clients
- Sauvegarde automatique à chaque modification

---

## 🎁 Système de promotions

### Calcul automatique

Le système vérifie automatiquement les conditions suivantes :

```javascript
// Promotion tous les 5 visites (sauf 15 et 25)
if (visites % 5 === 0 && visites !== 15 && visites !== 25) {
  → 50% de réduction
}

// Promotion spéciale 15ème visite
if (visites === 15) {
  → 100% GRATUIT
}

// Promotion spéciale 25ème visite
if (visites === 25) {
  → 100% GRATUIT
}
```

### Affichage des promotions

- Badge coloré sur la carte client
- Liste détaillée dans l'historique
- Montant économisé clairement indiqué

---

## ⚙️ Configuration

### Personnalisation des couleurs

Modifiez les variables CSS dans la balise `<style>` :

```css
:root {
  --rose-1: #ffb6a1;
  --rose-2: #ff89c2;
  --or-1: #ffe08a;
  --violet-1: #a35bd8;
  /* ... autres variables ... */
}
```

### Modification des promotions

Dans la fonction `checkPromotions(client)`, ligne ~1100 :

```javascript
// Ajustez les conditions selon vos besoins
if (visites % 5 === 0 && visites !== 15 && visites !== 25) {
  // Logique de promotion
}
```

### Désactivation des animations

Pour désactiver définitivement les animations :

```css
/* Ajoutez à la fin du CSS */
.falling-scissor,
.sparkle,
.bg-parallax::before,
.bg-parallax::after {
  display: none !important;
}
```

---

## 🔧 Maintenance

### Sauvegarde régulière

**Important** : Pensez à exporter régulièrement vos données !

1. Utilisez le bouton "📤 Exporter les données"
2. Conservez les fichiers JSON en lieu sûr
3. Testez l'import sur une autre session

### Nettoyage des données

Pour réinitialiser l'application :

```javascript
// Dans la console du navigateur
localStorage.removeItem('clientsData');
location.reload();
```

### Compatibilité navigateur

Testé et fonctionnel sur :
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

---

## 🐛 Résolution de problèmes

### Les données ne se sauvent pas

**Solution** : Vérifiez que le localStorage n'est pas désactivé
```javascript
// Testez dans la console
typeof(Storage) !== "undefined"
// Doit retourner true
```

### Les animations sont lentes

**Solution** : Cliquez sur "⏸️ Mettre en pause les animations"

### L'import ne fonctionne pas

**Solution** : Vérifiez le format du fichier JSON
- Doit contenir une propriété `clients` (array)
- Format d'export valide depuis l'application

---

## 📱 Responsive Design

L'application s'adapte automatiquement aux différentes tailles d'écran :

- 📱 **Mobile** : < 768px (layout en colonne)
- 💻 **Tablette** : 768px - 1024px (layout mixte)
- 🖥️ **Desktop** : > 1024px (layout complet)

---

## 🔐 Sécurité et confidentialité

- ✅ Données stockées localement (pas de serveur externe)
- ✅ Aucune connexion internet requise après chargement
- ✅ Pas de collecte de données
- ⚠️ Pensez à exporter régulièrement vos données
- ⚠️ Sauvegardez les exports JSON en lieu sûr

---

## 🚀 Améliorations futures

Idées de fonctionnalités à développer :

- [ ] Multi-utilisateurs (coiffeurs différents)
- [ ] Système de rendez-vous
- [ ] Notifications de rappel
- [ ] Graphiques avancés
- [ ] Export PDF des rapports
- [ ] Connexion à une base de données cloud
- [ ] Application mobile native
- [ ] Mode sombre

---

## 📄 Licence

© 2025 MD COLOR - Tous droits réservés

Cette application a été développée pour un usage interne du salon MD COLOR.

---

## 👤 Auteur

**Jean-Claude Lugo**

- Développeur de l'application MD COLOR
- Contact : [via le salon MD COLOR]

---

## 🙏 Remerciements

Merci d'utiliser cette application pour la gestion de votre salon de coiffure !

Pour toute question ou suggestion d'amélioration, n'hésitez pas à nous contacter.

---

## 📞 Support

Pour obtenir de l'aide :

1. Consultez d'abord ce README
2. Vérifiez la section "Résolution de problèmes"
3. Contactez le support technique MD COLOR

---

**Version** : 1.0  
**Dernière mise à jour** : Novembre 2025  
**Statut** : ✅ Production

---

Made with 💜 for MD COLOR Salon de Coiffure
