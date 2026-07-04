# Analytics, Architecture de Données & SEO Technique - Projet Grand Bkam Groupe

Ce projet présente l'infrastructure technique, la modélisation des métadonnées et la mise en place du pipeline de collecte de données pour le site institutionnel de **Grand Bkam Groupe** (https://grandbkamgroupe.com).

L'objectif de ce projet était de concevoir une architecture web optimisée pour l'exploration par les algorithmes de recherche, de structurer des données brutes pour alimenter l'Aperçu IA (SGE) de Google, et de configurer des flux d'acquisition de leads de bout en bout.

---

## Stack Technique & Compétences Data

* **Gestion de Version & Déploiement CI/CD :** GitHub, Netlify Engine (Hébergement distribué).
* **Architecture de Métadonnées :** JSON-LD (Schema.org v23.0), XML (Modélisation d'arborescence de données).
* **Data Pipelines & Ingestion :** Formspree API (Captation et routage de données asynchrones).
* **Web Analytics & Data Monitoring :** Google Search Console API.

---

## Réalisations Techniques & Dimension Analytique

### 1. Modélisation de Données Structurées (JSON-LD)
Afin d'alimenter le graphe de connaissances (Knowledge Graph) et l'Aperçu IA de Google, j'ai conçu et injecté un script d'architecture de données normalisé au format **Schema.org**. Ce script force l'alignement d'entités de données entre la plateforme web et les réseaux sociaux historiques (Facebook API) de l'entreprise :

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Grand-Bkam Groupe",
  "url": "https://grandbkamgroupe.com",
  "sameAs": [
    "https://facebook.com"
  ]
}
```

### 2. Modélisation d'Arborescence (Sitemap XML)
Création d'un dictionnaire de données structurelles au format `sitemap.xml`. Ce fichier cartographie l'index des tables de liens du site, optimisant le budget de crawl et réduisant le temps de traitement algorithmique du robot Googlebot.

### 3. Pipeline de Collecte de Formulaires (Data Ingestion)
Mise en place d'un tunnel de transmission de données utilisateurs (Leads) via l'intégration de **Formspree**. Le processus capture les données brutes saisies dans le formulaire client du site, applique un protocole d'acheminement asynchrone, et transfère proprement les attributs textuels vers la boîte de réception finale sans fuite de données.

---

## Suivi des Performances (Data Monitoring)

Le projet intègre le suivi via l'API **Google Search Console** pour auditer en continu :
* Le volume d'impressions et le taux de clics (CTR).
* L'analyse des requêtes de mots-clés via des algorithmes NLP (Natural Language Processing) de Google.
* La détection des erreurs d'exploration ou de couverture réseau (Status Codes 404, 500).

**Résultat :** Indexation technique complète et validation de l'accessibilité du domaine par l'algorithme Google en moins de 24 heures.

---

## Compétences Transverses Démontrées (Soft Skills)
* **Business Understanding :** Traduction des besoins de visibilité d'un client réel en solutions techniques chiffrées.
* **Autonomie & DevOps :** Gestion complète du cycle de vie du produit (Achat domaine Safaricloud, routage DNS, déploiement Cloud Netlify).

<img width="1900" height="915" alt="image" src="https://github.com/user-attachments/assets/eee7c972-fcd2-4bf7-b4e2-09c3a20a4f1f" />

