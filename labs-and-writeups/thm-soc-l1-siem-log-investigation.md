# 🛡️ Write-Up : SIEM Log Investigation — Splunk & Elastic Stack (TryHackMe)

## 📌 Contexte & Objectif
* **Plateforme / Parcours :** TryHackMe — *SOC Level 1* (Module *Core SOC Solutions* : *Introduction to SIEM*, *Splunk: The Basics*, *Elastic Stack: The Basics*)[cite: 5]
* **Rôle simulé :** Analyste SOC Tier 1 (L1)
* **Objectif :** Comprendre l'architecture d'un SIEM, collecter et corréler des journaux d'événements (*logs*), et mener une investigation pratique à l'aide de requêtes de recherche sur **Splunk** et **Elastic Stack (ELK)**.

---

## 🔍 Méthodologie d'Investigation SIEM (SOC L1 Workflow)
Lorsqu'une alerte remonte dans un SIEM, l'investigation suit une démarche structurée pour passer du bruit général à la preuve technique :
1. **Définition du périmètre temporel (*Timeframe*) :** Isoler la fenêtre de temps exacte autour de l'événement suspect pour réduire le volume de données.
2. **Filtrage & Ciblage :** Restreindre la recherche par source de données (*Index* / *Data View*), adresse IP, nom d'hôte (*Host*), utilisateur ou code d'événement (*Event ID*).
3. **Corrélation & Timeline :** Reconstruire la chronologie des actions (ex. : échecs de connexion répétés suivis d'un succès, puis création d'un processus suspect).
4. **Qualification :** Déterminer s'il s'agit d'un **True Positive**, d'un **False Positive** ou d'un **Benign True Positive** avant d'escalader.

---

## 🧪 Investigation Pratique : Splunk & Elastic Stack (*ELK*)

### 1. Investigation avec Splunk (*SPL — Search Processing Language*)
Dans le lab *Splunk: The Basics*, l'exploration des logs s'appuie sur la combinaison de filtres clés-valeurs et de commandes de transformation via le pipe (`|`) :
* **Filtrage de base :** Sélection de l'index et ciblage d'un champ précis (ex. : `index=main sourcetype=...` ou recherche d'une IP / d'un utilisateur).
* **Commandes d'analyse utilisées :**
  * `stats count by <champ>` : Compter les occurrences pour repérer des pics d'activité anormaux (ex. : brute force).
  * `table` / `fields` : Isoler uniquement les colonnes pertinentes pour la lecture.
  * `sort` / `dedup` : Trier chronologiquement ou supprimer les doublons.

### 2. Investigation avec Elastic Stack (*Kibana & KQL*)
Dans le lab *Elastic Stack: The Basics*, l'analyse s'effectue via l'interface **Kibana** (*Discover*) en utilisant le langage **KQL (*Kibana Query Language*)** :
* **Filtrage KQL :** Utilisation d'opérateurs booléens (`AND`, `OR`, `NOT`) et de correspondances exactes sur les champs indexés (ex. : `host.name : "..." and event.code : "..."`).
* **Visualisation & Champs :** Inspection rapide des valeurs les plus fréquentes (*Top values*) dans la barre latérale de Kibana pour repérer les anomalies.

### 3. Synthèse & Escalade (*Alert Reporting*)
En cas de détection d'une activité malveillante confirmée dans le SIEM, les éléments suivants sont consolidés pour le rapport L2 :
* **Source de données (*Index / Log Source*)
* **Indicateurs de Compromission (IoCs) relevés :**
  * IP / Hôte source
  * Compte utilisateur ciblé
  * Processus / Événement clé
* **Chronologie (*Timeline*)

---

## 🛡️ Recommandations Défensives & Remédiation
* **Tuning des règles de détection :** Ajuster les seuils d'alerte du SIEM pour réduire les faux positifs tout en conservant une visibilité sur les comportements anormaux.
* **Centralisation & Rétention des logs :** S'assurer que les sources critiques (contrôleurs de domaine, EDR, pare-feu, serveurs web) remontent correctement et de manière horodatée (NTP) vers le SIEM.
* **Confinement :** Isoler la machine compromise via l'EDR et bloquer les indicateurs malveillants en cas d'incident confirmé.

---

## 💡 Ce que j'ai retenu
* **Complementarité SIEM / EDR / SOAR :** L'EDR apporte la visibilité fine et la réponse sur les postes (*endpoints*), le SIEM centralise et corrèle l'ensemble des logs du réseau, et le SOAR automatise les tâches répétitives de triage et de réponse.
* **La logique prime sur l'outil :** Que l'on utilise **SPL** sous Splunk ou **KQL** sous Elastic, la démarche d'enquête reste identique : cibler, filtrer, corréler et documenter les preuves.
