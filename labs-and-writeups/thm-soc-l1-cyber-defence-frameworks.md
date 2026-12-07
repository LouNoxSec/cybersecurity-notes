# 🧭 Méthodologie : Cyber Defence Frameworks (TryHackMe SOC L1)

## 📌 Contexte & Objectif
* **Plateforme / Parcours :** TryHackMe — *SOC Level 1* (Module *Cyber Defence Frameworks* : *Pyramid of Pain*, *Cyber Kill Chain*, *Unified Kill Chain*, *MITRE*)
* **Objectif :** Utiliser des référentiels reconnus pour structurer l'analyse d'une intrusion, identifier la phase d'attaque en cours, évaluer la pertinence des indicateurs (*IoCs* vs *TTPs*) et renforcer la détection.

---

## 🔺 1. La Pyramide de la Douleur (*Pyramid of Pain*)
Ce modèle classe les indicateurs d'attaque selon la difficulté (« douleur ») qu'éprouve un adversaire lorsqu'on bloque ou détecte cet élément :

1. **Hash Values (MD5, SHA256) — *Trivial* :** Très facile à modifier pour l'attaquant (un simple bit changé modifie le hash).
2. **IP Addresses — *Easy* :** Facile à contourner via des VPN, proxys ou infrastructures cloud jetables.
3. **Domain Names — *Simple* :** Relativement simple à changer, bien que nécessitant l'enregistrement d'un nouveau domaine.
4. **Network / Host Artifacts — *Annoying* :** Traces laissées sur le réseau ou le système (User-Agent spécifique, clés de registre, chemins de fichiers).
5. **Tools — *Challenging* :** Outils utilisés par l'attaquant (ex. : Mimikatz, Cobalt Strike). Les bloquer oblige l'adversaire à développer ou adopter d'autres outils.
6. **TTPs (*Tactics, Techniques, and Procedures*) — *Tough* :** Le comportement global et la méthode opératoire. C'est le niveau le plus difficile à changer pour l'attaquant et donc le plus précieux pour la détection SOC.

---

## ⛓️ 2. Cyber Kill Chain & Unified Kill Chain

### Lockheed Martin Cyber Kill Chain (7 phases)
Modèle séquentiel permettant d'identifier à quelle étape d'une intrusion périmétrique se situe l'attaquant afin de casser la chaîne :
1. **Reconnaissance :** Collecte d'informations sur la cible (OSINT, scan).
2. **Weaponization :** Création de la charge utile malveillante (*payload*) couplée à un exploit.
3. **Delivery :** Transmission du vecteur d'attaque (phishing, clé USB, site compromis).
4. **Exploitation :** Exécution du code malveillant sur le système cible.
5. **Installation :** Mise en place d'une porte dérobée (*backdoor*) ou de persistance.
6. **Command & Control (C2) :** Établissement d'un canal de communication vers le serveur de l'attaquant.
7. **Actions on Objectives :** Exfiltration de données, chiffrement (ransomware) ou destruction.

### Unified Kill Chain (18 phases)
* **Apport clé :** Complète la *Cyber Kill Chain* (souvent jugée trop centrée sur le périmètre) en détaillant les mouvements internes (*In*, *Through*, *Out*) : pivot, élévation de privilèges (*Privilege Escalation*), mouvement latéral (*Lateral Movement*) et collecte interne.

---

## 🧩 3. L'Écosystème MITRE (*ATT&CK, CAR, D3FEND*)
* **MITRE ATT&CK :** Base de connaissances mondiale répertoriant les **Tactiques** (le *pourquoi* : Initial Access, Persistence, Lateral Movement...) et les **Techniques** (le *comment* : ex. `T1566` Phishing, `T1059` Command and Scripting Interpreter) observées chez de vrais groupes d'attaquants.
* **MITRE CAR (*Cyber Analytics Repository*) :** Catalogue de règles et d'analyses comportementales basées sur ATT&CK pour aider les équipes SOC à détecter les techniques.
* **MITRE D3FEND :** Référentiel des contre-mesures défensives (durcissement, détection, isolation) à mettre en face des techniques ATT&CK.
* **MITRE Engage :** Cadre dédié à la déception défensive (*honeypots*, leurres) et à l'étude du comportement adverse.

---

## 🛠️ Application Pratique en SOC L1 (*Workflow*)
Lors d'une investigation (phishing, alerte EDR ou SIEM), ces frameworks servent à enrichir le rapport d'escalade :
1. **Qualifier l'indicateur (*Pyramid of Pain*) :** Ne pas s'arrêter au blocage d'une IP ou d'un hash ; chercher les artefacts et les **TTPs**.
2. **Situer l'attaque (*Kill Chain*) :** Déterminer si l'alerte correspond à une simple tentative de livraison (*Delivery*) bloquée ou à une compromission avancée (*C2* / *Lateral Movement*).
3. **Cartographier (*MITRE ATT&CK*) :** Associer l'ID de technique (ex. `T1566.001` — *Spearphishing Attachment*) dans le ticket SOC pour standardiser la communication avec le niveau 2 et améliorer les règles SIEM.

---

## 💡 Ce que j'ai retenu (*Key Takeaways*)
* Bloquer un **hash** ou une **IP** protège à court terme, mais détecter un **TTP** via **MITRE ATT&CK** protège durablement contre toute une famille d'attaques.
* L'**Unified Kill Chain** comble les angles morts de la *Cyber Kill Chain* classique sur tout ce qui se passe une fois que l'attaquant a déjà mis un pied dans le réseau interne.
