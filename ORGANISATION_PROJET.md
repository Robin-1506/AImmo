# 🧭 Organisation du Projet AImmo

Ce document définit les rôles de chaque membre de l'équipe, le vocabulaire commun du projet, ainsi que les grandes étapes à suivre pour mener à bien le développement de l'application AImmo.

---

## 📖 Lexique & Vocabulaire

Afin que toute l'équipe parle le même langage, voici quelques termes techniques clés pour le projet :
- **Scraping / Crawling** : Action de récupérer automatiquement des données sur des sites web (ex: annonces immobilières).
- **Pipeline de données** : Processus automatisé d'extraction, de nettoyage et de chargement des données depuis leur source jusqu'à l'application.
- **Machine Learning (ML)** : Intelligence Artificielle basée sur l'apprentissage statistique. Ex: Un algorithme entraîné sur un historique de ventes pour prédire le prix au m² d'un nouveau bien.
- **LLM (Large Language Model)** : Modèle d'intelligence artificielle spécialisé dans la compréhension et la génération de texte. Il sera le "cerveau" de l'assistant conversationnel.
- **Frontend / UI** : L'interface utilisateur avec laquelle la personne finale va interagir. Dans ce projet, l'interface sera réalisée avec **Streamlit**.
- **Backend / API** : La partie "cachée" qui gère la logique de l'application, les requêtes à la base de données et fait le pont entre les modèles d'IA et l'interface.

---

## 🎭 Rôles et Responsabilités

Bien que l'équipe doive collaborer étroitement, voici les responsabilités inhérentes à chaque rôle :

### 1. Data Engineer (Axel)
**Mission principale :** L'alimentation et la structuration des données.
- Identifier et se connecter aux différentes sources de données.
- Construire les scripts de récupération (scraping, requêtes API).
- Nettoyer et stocker les données de façon sécurisée et structurée pour que le reste de l'équipe puisse les exploiter facilement.

### 2. Data Scientist (Mathis)
**Mission principale :** L'analyse et la valorisation des données.
- Analyser les données récoltées pour en dégager des tendances de marché (Data Analyse).
- Sélectionner, entraîner et ajuster des modèles prédictifs (ex: estimer le prix de vente d'un bien en fonction de ses caractéristiques).
- Packager le modèle pour qu'il puisse être intégré au logiciel final.

### 3. AI Engineer (Benoit)
**Mission principale :** L'intelligence conversationnelle.
- Imaginer et concevoir le Chatbot (choix du modèle, architecture).
- Connecter le LLM aux données réelles du projet (ex: architecture RAG) pour que l'assistant donne des réponses ancrées dans la réalité du marché.
- Gérer le contexte mémoire des conversations pour créer une assistance 24/7 de qualité.

### 4. Frontend / DevOps (Robin)
**Mission principale :** L'interface utilisateur et le déploiement.
- Créer une interface utilisateur intuitive avec **Streamlit** (filtres, cartes, affichage des résultats).
- Intégrer les travaux de toute l'équipe (données d'Axel, prédictions de Mathis, Chatbot de Benoit) ensemble dans l'application.
- Développer le module de génération de rapport PDF.
- Héberger (mettre en production) l'application pour qu'elle soit accessible sur le web.

---

## 🗺️ Les Grandes Étapes du Projet (Roadmap indicative)

Voici le fil rouge du projet. Les choix techniques précis pour réaliser ces étapes sont volontairement laissés à la discrétion de l'équipe :

1. **Phase 1 : Cadrage et Architecture (En cours)**
   - Définition du besoin, des rôles et de l'organisation GitHub.
   - Choix finaux des technologies de stockage et d'hébergement.

2. **Phase 2 : Socle de Données (Collecte & Stockage)**
   - Récupération des premières données brutes.
   - Mise à disposition d'un environnement de données (Base de données ou fichiers propres) utilisable par tous.

3. **Phase 3 : Modélisation et Intelligence (ML & IA)**
   - Analyse exploratoire.
   - Développement des premiers modèles d'estimation de prix.
   - Développement et spécialisation de l'assistant virtuel (Chatbot).

4. **Phase 4 : Développement de l'Interface & Intégration (Frontend)**
   - Maquettage du Dashboard Streamlit.
   - Connexion de l'interface aux données et intégration des modèles d'IA.
   - Ajout des exports (ex: PDF).

5. **Phase 5 : Déploiement et Test (Production)**
   - Mise en ligne du projet complet sur un serveur.
   - Validation de bout-en-bout (Bug fixing).
   - Livraison finale.
