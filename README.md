# mobile-bus-ticket-system

Une application mobile complète pour la réservation de billets de bus, développée avec React Native et Firebase. Ce projet de portfolio démontre un parcours utilisateur complet et intuitif pour l'achat de billets en ligne.

---

### ✨ Fonctionnalités Clés

*   **Authentification Utilisateur :** Écran de connexion simple pour accéder à l'application.
*   **Recherche de Trajets :** Permet de rechercher des bus disponibles en fonction du lieu de départ, de la destination et de la date.
*   **Affichage des Résultats :** Liste claire des bus disponibles avec les horaires et les informations pertinentes.
*   **Sélection de Siège Interactive :** Une interface visuelle pour choisir son siège directement sur un plan du bus.
*   **Base de Données en Temps Réel :** Utilisation de Firebase pour une synchronisation instantanée des données (disponibilité des sièges, etc.).

---

### 🛠️ Stack Technique

*   **Framework :** React Native
*   **Base de Données :** Firebase (Realtime Database)
*   **Langage :** JavaScript
*   **Navigation :** React Navigation
*   **Style :** React Native StyleSheet API

---

### ⚠️ État du Projet & Problèmes Connus

Ce projet a été développé principalement comme un **portfolio pour démontrer les compétences en frontend avec React Native**.

*   **Problèmes de Sécurité Backend :** La logique est gérée côté client et la base de données Firebase n'est pas sécurisée avec des règles complexes. Pour une application en production, il serait indispensable de développer un backend dédié (par exemple avec Node.js/Express) pour gérer la logique métier et sécuriser les transactions.

---

### 🚀 Guide d'Installation

Pour lancer ce projet localement, suivez ces étapes :

1.  **Clonez le dépôt :**
    ```bash
    git clone https://github.com/TonNomUtilisateur/Ton-Nom-De-Projet.git
    cd Ton-Nom-De-Projet
    ```

2.  **Installez les dépendances :**
    ```bash
    npm install
    ```

3.  **Configurez Firebase :**
    *   Créez un nouveau projet sur la [console Firebase](https://console.firebase.google.com/).
    *   Activez la **Realtime Database**.
    *   Importez les données de test. Un fichier de données (`dummy-data.json` ou similaire) se trouve dans le répertoire principal.
    *   Allez dans les paramètres de votre projet Firebase et récupérez vos informations de configuration (apiKey, authDomain, etc.).

4.  **Connectez l'application à Firebase :**
    *   Ouvrez le fichier `config.js` dans le projet.
    *   Collez vos informations de configuration Firebase à l'intérieur.

5.  **Lancez l'application :**
    ```bash
    npx react-native run-android
    # ou
    npx react-native run-ios
    ```

---

👤 **Auteur**
*   Hanine Ramdhane 