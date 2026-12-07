# 🛡️ Write-Up : Phishing Analysis & Campaign Investigation (TryHackMe)

## 📌 Contexte & Objectif
* **Plateforme / Parcours :** TryHackMe — *SOC Level 1* (Module *Phishing Analysis* : *Phishing Analysis Fundamentals*, *Phishing Emails in Action*, *Phishing Analysis Tools*, *Phishing Prevention* + Challenges *The Greenholt Phish*, *Snapped Phish-ing Line*, *Phishing Unfolding*)
* **Rôle simulé :** Analyste SOC Tier 1 / Incident Responder
* **Objectif :** Maîtriser l'anatomie technique d'un email, analyser des échantillons réels de phishing à l'aide d'outils d'investigation (*OSINT*, *sandboxes*, analyseurs d'en-têtes) et retracer le déroulement d'une attaque sur le réseau d'entreprise.

---

## 🔍 Méthodologie d'Investigation Technique (*Email Forensics*)
L'analyse approfondie d'un email suspect s'articule autour de quatre axes complémentaires :
1. **Inspection des En-têtes (*Email Headers*) :**
   * Remonter la chaîne des serveurs relais (`Received` du bas vers le haut) pour identifier l'adresse IP d'origine réelle (`X-Originating-IP`).
   * Comparer les champs `From`, `Return-Path` et `Reply-To` pour déceler toute usurpation d'identité (*spoofing*).
   * Vérifier les mécanismes d'authentification **SPF**, **DKIM** et **DMARC** (`Authentication-Results`).
2. **Analyse du Corps & de l'Ingénierie Sociale :**
   * Repérer les leviers psychologiques (urgence, menace financière, usurpation d'un service interne ou d'un fournisseur) et les anomalies visuelles ou linguistiques.
3. **Analyse des URLs (*Defanging & Reputation*) :**
   * Neutraliser les liens (`hxxp://`, `[.]`) avant manipulation.
   * Vérifier les redirections, l'âge du domaine (*WHOIS*) et la réputation sur des plateformes de *Threat Intelligence*.
4. **Analyse des Pièces Jointes (*Static & Dynamic Analysis*) :**
   * Calculer l'empreinte cryptographique (**SHA-256**) sans ouvrir le fichier.
   * Rechercher le hash et observer le comportement du fichier (macros, scripts, connexions C2) dans une *sandbox*.

---

## 🛠️ Boîte à Outils d'Analyse (*Phishing Analysis Tools*)
* **Analyse d'en-têtes :** *Messageheader* (Google Admin Toolbox), *MXToolbox*.
* **Réputation & Threat Intel :** *VirusTotal*, *Talos Intelligence*, *AbuseIPDB*, *URLScan.io*, *Browserling* (navigation isolée).
* **Analyse de fichiers / Sandboxes :** *Any.Run*, *Hybrid Analysis*, *PhishTool*.
* **Outils locaux (analyse statique) :** `sha256sum`, `strings`, `exiftool`, `oledump` (inspection de macros Office).

---

## 🧪 Mise en Pratique : Challenges & Scénarios (*The Greenholt Phish*, *Snapped Phish-ing Line*, *Phishing Unfolding*)

### 1. Analyse d'un email malveillant ciblé (*The Greenholt Phish*)
* **Démarche :** Extraction de l'IP expéditrice réelle via les en-têtes bruts (`.eml`), identification du domaine utilisé et inspection de la pièce jointe / du lien intégré.

### 2. Démantèlement d'une campagne de phishing (*Snapped Phish-ing Line*)
* **Démarche :** Corrélation de plusieurs emails malveillants, analyse des redirections d'URLs et identification de l'infrastructure partagée par l'attaquant.


### 3. Investigation d'une attaque active (*Phishing Unfolding*)
* **Démarche :** Suivi de la chaîne d'attaque (*Cyber Kill Chain*) depuis la réception du mail jusqu'aux actions post-exploitation sur le réseau interne (corrélation avec les logs réseau/endpoint).
---

## 🛡️ Prévention & Remédiation (*Phishing Prevention*)
* **Authentification & Filtrage Messagerie :** Déployer **SPF**, signer les emails sortants avec **DKIM** et appliquer une politique **DMARC** stricte (`p=reject` ou `p=quarantine`).
* **Durcissement Technique :** Bloquer l'exécution des macros Office provenant d'Internet, filtrer les extensions dangereuses (`.exe`, `.vbs`, `.js`, `.iso`, `.html` piégés) et activer la réécriture/analyse des liens au clic (*Safe Links*).
* **Confinement & Réponse :** Purger les emails malveillants de toutes les boîtes de réception concernées, bloquer les IoCs (IPs, domaines, hashes) sur le proxy/EDR et réinitialiser les accès des utilisateurs ayant interagi avec le leurre.

---

## 💡 Ce que j'ai retenu
* **Ne jamais se fier au champ `From` affiché :** Seule la lecture méthodique des en-têtes bruts (en remontant les champs `Received` de bas en haut) permet de vérifier la provenance technique réelle d'un message.
* **Sécurité opérationnelle (OPSEC) de l'analyste :** Toujours manipuler les artefacts dans un environnement isolé (*VM / sandbox*) et neutraliser (*defang*) systématiquement les URLs et adresses IP dans les rapports d'incident.
