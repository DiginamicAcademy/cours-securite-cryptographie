# Syllabus — La cryptographie

## 1. Fiche signalétique

| Rubrique | Information |
|---|---|
| Intitulé du module | La cryptographie |
| Titre RNCP | RNCP40573 — Expert en informatique et systèmes d'information |
| Bloc visé | BC03 — Concevoir et développer une application informatique (compétence C25) |
| Durée | 2 jours, soit 14 heures |
| Modalité | Autoformation guidée, avec un repère présentiel indicatif |
| Langue | Français |
| Version du cours documentée | v1.0.4 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/cours-securite-cryptographie> |
| Fiche France Compétences | <https://www.francecompetences.fr/recherche/rncp/40573/> |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent le titre RNCP40573 « Expert en informatique et systèmes d'information » et qui suivent la brique transversale de sécurité du parcours EISI. Il occupe les journées J5 et J6, après le module d'authentification (J4) et avant celui des applications et protocoles (J7-J9).

Il ne vise aucun bloc optionnel : le bloc BC03 est un bloc commun de la certification. Le module s'adresse donc aux candidats du titre, quel que soit le bloc optionnel qu'ils choisissent par ailleurs.

## 3. Prérequis

Aucun prérequis cryptographique n'est exigé : le cours part des fondamentaux.

- **Bases de Python** : le cours fait coder, et les exercices comme le TP supposent de lire et d'écrire des scripts simples.
- **Notions de réseau et de modèles de confiance** vues en J1-J4 du parcours.
- **Gestion des secrets** amorcée en J4.
- **Un poste de travail avec accès à Internet.**

Le TP intégrateur, facultatif, suppose en outre un serveur **MySQL** ou **MariaDB**, **Nginx**, `openssl` et `curl`. À défaut, un conteneur MySQL, une base **SQLite** locale ou un certificat auto-signé permettent de simuler ; le rapport doit alors indiquer ce que la simulation ne prouve pas.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, l'apprenant·e sait :

1. **Décrire** les quatre services rendus par la cryptographie : confidentialité, intégrité, authentification et non-répudiation.
2. **Expliquer** le principe du chiffrement symétrique et celui du chiffrement asymétrique.
3. **Distinguer** hachage, chiffrement et signature, et choisir la bonne primitive pour un besoin donné.
4. **Utiliser** une bibliothèque de cryptographie standard pour chiffrer, déchiffrer et hacher.
5. **Repérer** les erreurs d'implémentation courantes : mode ECB (*Electronic Codebook*), hachage MD5 (*Message-Digest 5*), sel absent, vecteur d'initialisation réutilisé.
6. **Choisir** un algorithme et une taille de clé adaptés à un usage donné.
7. **Décrire** le fonctionnement de TLS (*Transport Layer Security*) et de la confiance par certificats.
8. **Expliquer** le rôle d'une autorité de certification dans une infrastructure à clés publiques.
9. **Appliquer** le chiffrement des données au repos : bases de données, fichiers, sauvegardes.
10. **Mettre en œuvre** la gestion des secrets : coffre de secrets, variables d'environnement, rotation.
11. **Analyser** les failles de configuration courantes de HTTPS (*Hypertext Transfer Protocol Secure*) et de TLS.
12. **Évaluer** le compromis entre protection, performance et coût des choix de cryptographie.

### Contribution au bloc BC03

Le module est adossé au bloc **BC03 — Concevoir et développer une application informatique**. Il travaille la compétence **C25**, recensée dans le référentiel `RNCP.yaml` du module :

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP40573 — Expert en informatique et systèmes d'information | BC03 — Concevoir et développer une application informatique | C25 — Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses, afin de protéger les données et les systèmes tout en améliorant la visibilité et l'efficacité des développeurs dans leurs tâches. |

La contribution est transversale : les choix de primitives, le chiffrement des données au repos et en transit, la gestion des clés et des secrets, puis la réponse à une fuite de clé sont appliqués à une application de bout en bout. Les autres compétences du bloc BC03 ne sont pas travaillées par ce module.

## 5. Programme minuté

Les deux journées totalisent 14 heures, pauses comprises et déjeuner exclu. Les durées sont indicatives : les supports sont remis d'un coup et chacun avance à son rythme. Les durées de séance incluent la mise en route des exercices et leur correction collective ; les exercices longs se terminent en autonomie. Les exercices d'approfondissement (🔵) et les défis facultatifs (🔴) se poursuivent en autonomie ; ils ne sont pas nécessaires pour cocher le checkpoint de fin de journée.

### Jour 1 — 7 heures

| Séquence | Contenu | Durée |
|---|---|---:|
| Accueil et cadrage | Présentation du module, des objectifs et du rythme d'autoformation ; vérification de l'environnement Python. | 15 min |
| Chapitre 1 — Histoire et services | Les quatre services de la cryptographie, le secret partagé, ce que la cryptographie ne fait pas ; exercice « Classer les primitives ». | 55 min |
| Chapitre 2 — Du chiffre de César à AES | Chiffrement symétrique, modes ECB, CBC et GCM, vecteur d'initialisation, padding, aléa ; exercice « Casser le chiffre de César ». | 80 min |
| Pause | | 15 min |
| Chapitre 3 — Chiffrement asymétrique | Clé publique et clé privée, RSA, courbes elliptiques, échange hybride ; exercice « Chiffrer un fichier avec AES-GCM ». | 90 min |
| Chapitre 4 — Hachage et signature | Empreinte, HMAC (*Hash-based Message Authentication Code*), signature numérique ; ce que chaque primitive prouve. | 45 min |
| Pause | | 15 min |
| Chapitre 5 — Erreurs classiques | Cryptographie maison, ECB, MD5 et SHA-1, nonce réutilisé, sel absent, fuites par chronométrage. | 40 min |
| Chapitre 6 — Aléa et gestion des clés | Générateur adapté à la cryptographie, stockage des clés, cycle de vie, rotation, révocation. | 35 min |
| Pause | | 15 min |
| Synthèse et checkpoint | Points clés, QCM formatif lorsqu'il est disponible, auto-évaluation de la journée. | 15 min |
| **Total** | | **420 min, soit 7 h** |

L'exercice d'audit du chapitre 5 (🔵) et le défi de gestion des clés du chapitre 6 (🔴, facultatif) se poursuivent en autonomie.

### Jour 2 — 7 heures

| Séquence | Contenu | Durée |
|---|---|---:|
| Accueil et retour sur la journée 1 | Questions, rappels et articulation avec la journée 2. | 15 min |
| Chapitre 7 — TLS en pratique | Poignée TLS (*handshake*), en-têtes de sécurité, faiblesses de configuration, correction ; exercice « Diagnostiquer une configuration TLS ». | 80 min |
| Pause | | 15 min |
| Chapitre 8 — PKI et certificats | Chaîne de confiance, autorité de certification, révocation (CRL, OCSP), renouvellement. | 50 min |
| Pause | | 15 min |
| Chapitre 9 — Données au repos | Chiffrement de disque et chiffrement applicatif, colonnes sensibles, sauvegardes ; exercice « Chiffrer une colonne sensible ». | 95 min |
| Chapitre 10 — Gestion des secrets | Fuites dans le code, l'historique Git, les images et les journaux ; variables d'environnement, coffre de secrets, rotation. | 40 min |
| Pause | | 15 min |
| Chapitre 11 — Chiffrement des données data | Flux d'une chaîne data, chiffrement des entrepôts, séparation des clés, minimisation au titre du RGPD (*Règlement général sur la protection des données*). | 45 min |
| Chapitre 12 — Compromis et réponse | Coût du chiffrement, arbitrage protection-performance-coût, réponse à une fuite de clé. | 35 min |
| Synthèse et checkpoint | Points clés, auto-évaluation de la journée, préparation du TP intégrateur. | 15 min |
| **Total** | | **420 min, soit 7 h** |

L'exercice d'audit des secrets du chapitre 10 (🔵) et le défi de rotation du chapitre 12 (🔴, facultatif) se poursuivent en autonomie. Le **TP intégrateur** (3 h 30, facultatif) s'ajoute à ces 14 heures ; il peut être réparti entre les deux journées.

## 6. Méthodes pédagogiques

- **Autoformation guidée** : les supports sont remis d'un coup, chacun avance à son rythme ; la journée est une unité de contenu, pas un créneau à remplir.
- **Fil rouge** : les exemples suivent la fromagerie DIGICHEESE (l'entreprise d'étude du parcours) et le TP plonge dans le Laboratoire Valmont, un système d'information réaliste.
- **Ateliers rapides** de 5 à 10 minutes pour manipuler une notion avant de la formaliser.
- **Exercices intégrés aux chapitres**, suivis d'une correction dépliable « Voir la correction » ; les approfondissements « Pour aller plus loin » restent facultatifs.
- **Mise en commun et checkpoints** de fin de journée pour vérifier les acquis et repérer les notions à revoir.
- **Progressivité** : du chiffre de César aux mécanismes modernes (AES-GCM, TLS, PKI), chaque notion entre par le cas le plus simple.
- **Aucune implémentation d'algorithme** : on choisit et on utilise une bibliothèque standard, on n'écrit jamais sa cryptographie.
- **TP intégrateur facultatif** pour réinvestir les douze chapitres sur un cas complet, de la primitive à la réponse à incident.

## 7. Moyens

- Support de cours `Readme.md` et douze chapitres (`01-…` à `12-…`), à la racine du dépôt du cours.
- Glossaire et ressources `A-Glossaire-et-ressources.md`.
- Neuf exercices intégrés aux chapitres, avec leur correction dépliable.
- QCM formatif, lorsqu'il est disponible.
- Sujet du TP intégrateur `tp/TP-INTEGRATEUR.md` (facultatif, 3 h 30).
- Python 3 et la bibliothèque `cryptography` pour les exercices et le TP.
- MySQL ou MariaDB, Nginx, `openssl` et `curl` pour le TP ; à défaut, les simulations décrites dans le sujet.
- Un poste de travail avec accès à Internet.

## 8. Modalités d'évaluation

- **Évaluation formative** : les neuf exercices intégrés, avec leur correction dépliable ; le QCM formatif, lorsqu'il est disponible ; les checkpoints de fin de journée. Ces travaux servent à se situer et ne sont pas notés.
- **Évaluation certificative** : le **TP intégrateur**, facultatif, noté sur 20 s'il est rendu. C'est le seul élément noté au bulletin du cours. Il mobilise les douze chapitres et se déroule sur 3 h 30, à répartir entre les deux journées.
- **Rendu attendu** : le dossier `valmont-securite/`, avec les huit étapes et le contrôle transversal décrits dans le sujet. Une auto-évaluation est fournie à la fin du sujet.

Le TP ne conditionne pas la poursuite du cours : il peut être rendu à l'issue des deux journées, ou ne pas être rendu.

## 9. Accessibilité

Les supports sont numériques et disponibles en Markdown ; ils peuvent être diffusés en PDF. Aucun support audio ou vidéo n'est obligatoire. Les exercices et le TP supposent un poste de travail avec Python et, pour le TP, les services cités à la section 3. Les besoins d'aménagement — temps, environnement, assistance — peuvent être examinés avec l'organisme de formation en amont de la session.

## 10. Ressources

### Référentiels et recommandations

- ANSSI — recommandations cryptographiques : <https://cyber.gouv.fr/>
- NIST — *Cryptographic Standards and Guidelines* : <https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines>
- CNIL — le RGPD : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees>
- RFC 8446 — TLS 1.3 : <https://www.rfc-editor.org/rfc/rfc8446.html>

### Outils

- Let's Encrypt : <https://letsencrypt.org/>
- Mozilla SSL Configuration Generator : <https://ssl-config.mozilla.org/>
- Qualys SSL Labs Server Test : <https://www.ssllabs.com/ssltest/>
- OWASP — *Cryptographic Storage Cheat Sheet* : <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
- HashiCorp Vault : <https://developer.hashicorp.com/vault>
- keylength.com : <https://www.keylength.com/>
- Bibliothèque Python `cryptography` : <https://cryptography.io/>
- Cryptopals : <https://cryptopals.com/>

### Ouvrages

- Schneier, B. — *Applied Cryptography*.
- Aumasson, J.-P. — *Serious Cryptography*.

### Pour aller plus loin

- La cryptographie post-quantique : les algorithmes conçus pour résister aux ordinateurs quantiques, à suivre pour tout choix de long terme.
- Le glossaire du cours, `A-Glossaire-et-ressources.md`, pour les acronymes et les termes techniques.

## 11. Mise à jour

Ce syllabus a été établi le 3 décembre 2026 à partir de la version **v1.0.4** du cours « La cryptographie ». Il est régénéré à chaque version publiée du cours ; la version de référence est celle consignée dans `CoursPublic.lock`.
