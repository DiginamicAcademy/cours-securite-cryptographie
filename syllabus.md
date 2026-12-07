# Syllabus : La cryptographie

## 1. Fiche signalétique

| Rubrique | Information |
|---|---|
| Intitulé du module | La cryptographie |
| Titre RNCP | RNCP40573, Expert en informatique et systèmes d'information, niveau 7, délivré par 3W ACADEMY |
| Bloc visé | RNCP40573BC03, Concevoir et développer une application informatique |
| Durée | 2 jours, soit 14 heures |
| Mode de déroulement | Mixte : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Langue | Français |
| Version du cours documentée | v1.0.7 |
| Fiche France Compétences | <https://www.francecompetences.fr/recherche/rncp/40573/> |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent le titre RNCP40573, Expert en informatique et systèmes d'information, et qui suivent le bloc RNCP40573BC03, Concevoir et développer une application informatique. Il constitue la brique transversale de sécurité adossée à ce bloc.

Le module ne vise aucun autre titre et aucun bloc optionnel.

## 3. Prérequis

Aucun prérequis cryptographique n'est exigé : le cours part des fondamentaux.

- **Bases de Python** : les exercices et le TP supposent de lire et d'écrire des scripts simples.
- **Un poste de travail avec accès à Internet.**
- **Pour le TP intégrateur, facultatif** : un serveur MySQL ou MariaDB, Nginx, `openssl` et `curl`. À défaut, un conteneur MySQL, une base SQLite locale ou un certificat auto-signé permettent de simuler ; le rapport doit alors indiquer ce que la simulation ne prouve pas.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, vous savez :

1. **Décrire** les quatre services rendus par la cryptographie : confidentialité, intégrité, authentification et non-répudiation.
2. **Expliquer** le principe du chiffrement symétrique et celui du chiffrement asymétrique.
3. **Distinguer** hachage, chiffrement et signature, et choisir la bonne primitive pour un besoin donné.
4. **Utiliser** une bibliothèque de cryptographie standard pour chiffrer, déchiffrer et hacher.
5. **Repérer** les erreurs d'implémentation courantes : mode ECB (Electronic Codebook), hachage MD5 (Message-Digest 5), sel absent, vecteur d'initialisation réutilisé.
6. **Choisir** un algorithme et une taille de clé adaptés à un usage donné.
7. **Décrire** le fonctionnement de TLS (Transport Layer Security) et de la confiance par certificats.
8. **Expliquer** le rôle d'une autorité de certification dans une infrastructure à clés publiques.
9. **Appliquer** le chiffrement des données au repos : bases de données, fichiers, sauvegardes.
10. **Mettre en œuvre** la gestion des secrets : coffre de secrets, variables d'environnement, rotation.
11. **Analyser** les failles de configuration courantes de HTTPS (Hypertext Transfer Protocol Secure) et de TLS.
12. **Évaluer** le compromis entre protection, performance et coût des choix de cryptographie.

### Contribution au bloc RNCP40573BC03

Le module est adossé au bloc RNCP40573BC03, Concevoir et développer une application informatique. Il travaille la compétence suivante du référentiel :

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP40573, Expert en informatique et systèmes d'information | RNCP40573BC03, Concevoir et développer une application informatique | Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses |

La contribution est transversale : les choix de primitives, le chiffrement des données au repos et en transit, la gestion des clés et des secrets, puis la réponse à une fuite de clé sont appliqués à une application de bout en bout. Les autres compétences du bloc RNCP40573BC03 ne sont pas travaillées par ce module.

## 5. Programme minuté

Les deux journées totalisent 14 heures, déjeuner exclu. Chaque journée se déroule de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les durées des chapitres et des exercices reprennent celles du cours. Les exercices d'approfondissement et les défis facultatifs peuvent se poursuivre au-delà de la séance : ils ne conditionnent pas la suite du programme.

### Jour 1 : fondamentaux (7 heures)

| Horaire | Séquence | Contenu | Durée |
|---|---|---|---:|
| 9h00–9h15 | Accueil et cadrage | Présentation du module, des objectifs et du déroulement ; vérification de l'environnement Python. | 15 min |
| 9h15–10h10 | Chapitre 1, Histoire et services de la cryptographie | Les quatre services de la cryptographie, le secret partagé, ce que la cryptographie ne fait pas ; exercice Classer les primitives (20 min). | 55 min |
| 10h10–11h30 | Chapitre 2, Du chiffre de César à AES | Chiffrement symétrique, chiffre de César, substitution, AES, modes ECB, CBC et GCM, vecteur d'initialisation, padding, aléa ; exercice Casser le chiffre de César (30 min). | 80 min |
| 11h30–11h45 | Pause | | 15 min |
| 11h45–12h30 | Chapitre 3, Le chiffrement asymétrique : principes | Clé publique et clé privée, RSA, courbes elliptiques, échange de clés de Diffie-Hellman, échange hybride. | 45 min |
| 12h30–13h30 | Pause déjeuner | | 60 min |
| 13h30–14h15 | Chapitre 3, exercice Chiffrer un fichier avec AES-GCM | Mise en œuvre de la bibliothèque `cryptography`, nonce, détection d'une altération. | 45 min |
| 14h15–15h00 | Chapitre 4, Le hachage et la signature numérique | Empreinte, HMAC (Hash-based Message Authentication Code), signature numérique ; ce que chaque primitive prouve. | 45 min |
| 15h00–15h15 | Pause | | 15 min |
| 15h15–15h55 | Chapitre 5, Les erreurs classiques de cryptographie | Cryptographie maison, ECB, MD5 et SHA-1, nonce réutilisé, sel absent, fuites par chronométrage. | 40 min |
| 15h55–16h30 | Chapitre 6, L'aléa et la gestion des clés | Source d'aléa adaptée à la cryptographie, stockage des clés, cycle de vie, rotation, révocation. | 35 min |
| 16h30–16h45 | Synthèse et checkpoint | Points clés, QCM formatif lorsqu'il est disponible, auto-évaluation de la journée. | 15 min |
| 16h45–17h00 | Marge et questions | Absorption des décalages et questions individuelles. | 15 min |
| **Total hors déjeuner** | | | **420 min, soit 7 h** |

L'exercice d'audit du chapitre 5 (50 min) et le défi de gestion des clés du chapitre 6 (1 h 30, facultatif) se poursuivent au-delà de la séance.

### Jour 2 : cryptographie appliquée (7 heures)

| Horaire | Séquence | Contenu | Durée |
|---|---|---|---:|
| 9h00–9h15 | Accueil et retour sur la journée 1 | Questions, rappels et articulation avec la journée 2. | 15 min |
| 9h15–10h40 | Chapitre 7, TLS en pratique | Poignée de main TLS, en-têtes de sécurité, faiblesses de configuration, correction ; exercice Diagnostiquer une configuration TLS (30 min). | 85 min |
| 10h40–10h50 | Pause | | 10 min |
| 10h50–11h40 | Chapitre 8, PKI et certificats | Chaîne de confiance, autorité de certification, révocation (CRL, OCSP), renouvellement. | 50 min |
| 11h40–12h30 | Chapitre 9, Données au repos : principes | Chiffrement de disque et chiffrement applicatif, colonne sensible, index aveugle, sauvegardes. | 50 min |
| 12h30–13h30 | Pause déjeuner | | 60 min |
| 13h30–14h30 | Chapitre 9, exercice Chiffrer une colonne sensible | Chiffrement applicatif, migration des données, recherche par index, gestion de la clé. | 60 min |
| 14h30–15h20 | Chapitre 10, Gestion des secrets | Fuites dans le code, l'historique Git, les images et les journaux ; variables d'environnement, coffre de secrets, rotation. | 50 min |
| 15h20–15h30 | Pause | | 10 min |
| 15h30–16h20 | Chapitre 11, Chiffrement des données data | Flux d'une chaîne data, chiffrement des entrepôts, séparation des clés, minimisation au titre du RGPD (Règlement général sur la protection des données). | 50 min |
| 16h20–17h00 | Chapitre 12, Compromis et réponse | Coût du chiffrement, arbitrage protection-performance-coût, réponse à une fuite de clé ; checkpoint de fin de journée. | 40 min |
| **Total hors déjeuner** | | | **420 min, soit 7 h** |

L'exercice d'audit des secrets du chapitre 10 (55 min) et le défi de rotation du chapitre 12 (1 h 15, facultatif) se poursuivent au-delà de la séance. Le TP intégrateur (3 h 30, facultatif) s'ajoute à ces 14 heures ; il peut être réparti entre les deux journées ou réalisé après le module.

## 6. Méthodes pédagogiques

- **Formation animée** par un formateur ou une formatrice, en présentiel, à distance ou en mode mixte. Le formateur ou la formatrice ouvre chaque séquence, explicite les notions, anime les exercices et les synthèses, et ajuste le rythme du groupe.
- **Fil rouge** : les exemples suivent la fromagerie DIGICHEESE, l'entreprise d'étude du parcours ; le TP plonge dans le Laboratoire Valmont, un système d'information réaliste.
- **Exercices intégrés aux chapitres**, suivis d'une correction dépliable Voir la correction ; les approfondissements Pour aller plus loin restent facultatifs.
- **Progressivité** : du chiffre de César aux mécanismes modernes (AES-GCM, TLS, PKI), chaque notion entre par le cas le plus simple.
- **Aucune implémentation d'algorithme** : on choisit et on utilise une bibliothèque standard, on n'écrit jamais sa cryptographie.
- **Mise en commun et checkpoints** de fin de journée pour vérifier les acquis et repérer les notions à revoir.
- **TP intégrateur facultatif** pour réinvestir les douze chapitres sur un cas complet, de la primitive à la réponse à incident.

## 7. Moyens

- Formation animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance ; le mode de déroulement peut être présentiel, distanciel ou mixte.
- Support de cours : douze chapitres, du chapitre 1 au chapitre 12, et un glossaire.
- Neuf exercices intégrés aux chapitres, avec leur correction dépliable.
- QCM formatif, lorsqu'il est disponible.
- QCM évaluatif du cours, en ligne.
- Sujet du TP intégrateur (facultatif, 3 h 30).
- Python 3 et la bibliothèque `cryptography` pour les exercices et le TP.
- MySQL ou MariaDB, Nginx, `openssl` et `curl` pour le TP ; à défaut, les simulations décrites dans le sujet.
- Un poste de travail avec accès à Internet.
- Un outil d'évaluation en ligne / LMS pour le QCM.

## 8. Modalités d'évaluation

- **Évaluation formative** : les neuf exercices intégrés, avec leur correction dépliable ; le QCM formatif, lorsqu'il est disponible ; les checkpoints de fin de journée. Ces travaux servent à se situer et ne sont pas notés.
- **Évaluation notée** : le QCM évaluatif du cours porte sur les douze chapitres, en 20 questions, avec une tentative unique et un seuil de réussite de 70 %. Le TP intégrateur, facultatif, est le seul élément noté parmi les travaux pratiques : s'il est rendu, il compte pour la totalité de la note pratique du cours, sur 20. Il mobilise les douze chapitres et se déroule sur 3 h 30, à répartir entre les deux journées ou après le module.
- **Rendu attendu** : le dossier `valmont-securite/`, avec les huit étapes et le contrôle transversal décrits dans le sujet. Une auto-évaluation est fournie à la fin du sujet.

Le TP ne conditionne pas la poursuite du cours : il peut être rendu à l'issue des deux journées, ou ne pas être rendu.

## 9. Accessibilité

Les supports sont numériques et disponibles en Markdown ; ils peuvent être diffusés en PDF. Aucun support audio ou vidéo n'est obligatoire.

Les exercices et le TP supposent un poste de travail avec Python et, pour le TP, les services cités à la section 3. La formation peut se dérouler en présentiel, en distanciel ou en mode mixte ; en distanciel, elle suppose une connexion Internet et un poste de travail adapté.

Les besoins d'aménagement (temps, environnement, assistance) peuvent être examinés avec l'organisme de formation en amont de la session.

## 10. Ressources

Cette section présente les chapitres du cours, le glossaire et le TP intégrateur, puis des référentiels, des outils et des ouvrages. Pour chaque chapitre et pour le TP, le résumé indique ce qu'il apporte et les objectifs pédagogiques de la section 4 qu'il contribue à atteindre.

### Chapitres

**Chapitre 1, Histoire et services de la cryptographie.**
De la scytale de Sparte aux quatre services de la cryptographie, le chapitre installe le secret partagé et délimite ce que la cryptographie ne garantit pas. L'exercice Classer les primitives fait associer un besoin à la primitive qui le couvre.
*Portée pédagogique* : objectif 1 (décrire les quatre services), objectif 2 (expliquer le principe du chiffrement symétrique et asymétrique, annoncé par le secret partagé) et objectif 3 (distinguer hachage, chiffrement et signature dès le classement des primitives).

**Chapitre 2, Du chiffre de César à AES.**
Le chapitre montre pourquoi l'espace des clés et la structure du texte décident de la solidité, puis présente les modes ECB, CBC et GCM, le vecteur d'initialisation et l'aléa. L'exercice Casser le chiffre de César fait éprouver la force brute.
*Portée pédagogique* : objectif 2 (principe du chiffrement symétrique), objectif 5 (repérer ECB et un vecteur d'initialisation réutilisé) et objectif 6 (choisir un algorithme et une taille de clé).

**Chapitre 3, Le chiffrement asymétrique.**
Le chapitre explique la paire de clés, RSA et les courbes elliptiques, l'échange de clés de Diffie-Hellman et le chiffrement hybride. L'exercice Chiffrer un fichier avec AES-GCM met en œuvre la bibliothèque `cryptography` et fait constater le refus d'un contenu altéré.
*Portée pédagogique* : objectif 2 (principe du chiffrement asymétrique), objectif 4 (utiliser une bibliothèque standard pour chiffrer et déchiffrer) et objectif 6 (taille de clé et choix d'algorithme).

**Chapitre 4, Le hachage et la signature numérique.**
Le chapitre distingue l'empreinte, le HMAC et la signature numérique, et précise ce que chacun prouve. Il montre comment signer et vérifier un document, et pourquoi la comparaison doit se faire à temps constant.
*Portée pédagogique* : objectif 3 (distinguer hachage, chiffrement et signature et choisir la primitive) et objectif 4 (utiliser une bibliothèque standard pour hacher et vérifier).

**Chapitre 5, Les erreurs classiques de cryptographie.**
Le chapitre passe en revue les erreurs réelles : chiffrement maison, algorithmes et modes obsolètes, comparaison non constante, nonce réutilisé, sel absent, messages d'erreur trop bavards. L'exercice d'audit fait hiérarchiser les corrections d'un module qui traite des données sensibles.
*Portée pédagogique* : objectif 5 (repérer les erreurs d'implémentation), objectif 3 (choisir la bonne primitive) et objectif 4 (corriger avec une bibliothèque standard).

**Chapitre 6, L'aléa et la gestion des clés.**
Le chapitre traite la source d'aléa, le stockage et le cycle de vie des clés, puis la rotation et la révocation. Le défi facultatif fait rédiger un plan de gestion des clés complet.
*Portée pédagogique* : objectif 6 (choisir un algorithme et une taille de clé), objectif 10 (mettre en œuvre la gestion des secrets, notamment la rotation) et objectif 5 (écarter une source d'aléa prévisible).

**Chapitre 7, TLS en pratique.**
Le chapitre décrit les trois temps de la poignée de main TLS, la chaîne de confiance, HSTS et les erreurs de configuration les plus courantes. L'exercice Diagnostiquer une configuration TLS fait comparer une configuration Nginx à une politique de sécurité interne.
*Portée pédagogique* : objectif 7 (décrire TLS et la confiance par certificats), objectif 11 (analyser les failles de configuration de HTTPS et de TLS) et objectif 6 (choisir des versions et des suites de chiffrement).

**Chapitre 8, PKI et certificats.**
Le chapitre détaille la chaîne de confiance, le rôle de l'autorité de certification, la révocation (CRL, OCSP) et le renouvellement automatisé. Il montre comment vérifier une chaîne de certificats avec `openssl`.
*Portée pédagogique* : objectif 8 (expliquer le rôle d'une autorité de certification dans une infrastructure à clés publiques), objectif 7 (confiance par certificats) et objectif 11 (analyser les failles de configuration).

**Chapitre 9, Données au repos.**
Le chapitre distingue le chiffrement de disque, le chiffrement de colonne et la protection des sauvegardes, et montre quand chiffrer ou hacher une donnée. L'exercice Chiffrer une colonne sensible fait migrer des données, gérer la clé hors du code et construire un index de recherche.
*Portée pédagogique* : objectif 9 (appliquer le chiffrement des données au repos), objectif 4 (utiliser une bibliothèque standard), objectif 5 (repérer les mots de passe mal stockés) et objectif 10 (garder la clé hors du code).

**Chapitre 10, Gestion des secrets.**
Le chapitre recense les endroits où un secret fuit, puis présente les variables d'environnement, les coffres de secrets et la rotation sans interruption. L'exercice d'audit fait inventorier, évaluer et remédier à des secrets exposés.
*Portée pédagogique* : objectif 10 (mettre en œuvre la gestion des secrets) et objectif 5 (repérer un secret dans le code).

**Chapitre 11, Chiffrement des données data.**
Le chapitre cartographie les flux d'une chaîne data, montre comment chiffrer chaque tronçon et l'entrepôt, et applique la minimisation du RGPD. Il traite les clés par domaine et le compromis analytique des colonnes chiffrées.
*Portée pédagogique* : objectif 9 (chiffrement des données au repos, y compris l'entrepôt), objectif 10 (séparation et gestion des clés) et objectif 12 (arbitrer protection, performance et coût).

**Chapitre 12, Compromis et réponse.**
Le chapitre mesure le coût réel du chiffrement, défend la sobriété et décrit la réponse à une fuite de clé en quatre temps : révoquer, évaluer, ré-chiffrer, notifier. Le défi facultatif fait planifier une rotation sans interruption.
*Portée pédagogique* : objectif 12 (évaluer le compromis entre protection, performance et coût) et objectif 10 (mettre en œuvre la rotation et la gestion des secrets).

**Glossaire et ressources.**
Le glossaire rassemble les acronymes, les termes techniques et des ressources externes vérifiées. Il sert de référence pendant les exercices et le TP.
*Portée pédagogique* : il soutient l'ensemble des objectifs, en particulier l'objectif 1 (vocabulaire des services), l'objectif 3 (hachage, chiffrement, signature), l'objectif 7 et l'objectif 8 (TLS, PKI), l'objectif 9 (données au repos) et l'objectif 10 (secrets et rotation).

**TP intégrateur, Sécuriser un système de bout en bout.**
Facultatif et noté s'il est rendu, le TP sécurise de bout en bout le système d'information du Laboratoire Valmont : besoins et primitives, données au repos, échange de clé, signature, clés et secrets, TLS, flux de données et réponse à une fuite. Il mobilise les douze chapitres.
*Portée pédagogique* : il réinvestit les objectifs 1 et 3 (recenser les besoins et choisir les primitives), 4 (mettre en œuvre les bibliothèques), 5 (éviter les erreurs classiques), 6 (choisir les algorithmes et les clés), 7 et 8 (TLS et PKI), 9 (données au repos), 10 (secrets et rotation), 11 (failles de configuration) et 12 (compromis et réponse à incident).

### Référentiels et recommandations

- ANSSI, recommandations cryptographiques : <https://cyber.gouv.fr/>
- NIST, Cryptographic Standards and Guidelines : <https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines>
- CNIL, le RGPD : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees>
- RFC 8446, TLS 1.3 : <https://www.rfc-editor.org/rfc/rfc8446.html>

### Outils

- Let's Encrypt : <https://letsencrypt.org/>
- Mozilla SSL Configuration Generator : <https://ssl-config.mozilla.org/>
- Qualys SSL Labs Server Test : <https://www.ssllabs.com/ssltest/>
- OWASP, Cryptographic Storage Cheat Sheet : <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
- HashiCorp Vault : <https://developer.hashicorp.com/vault>
- keylength.com : <https://www.keylength.com/>
- Bibliothèque Python `cryptography` : <https://cryptography.io/>
- Cryptopals : <https://cryptopals.com/>

### Ouvrages

- Schneier, B., *Applied Cryptography*.
- Aumasson, J.-P., *Serious Cryptography*.

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours documentée : v1.0.7.
- Référentiel RNCP consulté le 7 décembre 2026 : RNCP40573, <https://www.francecompetences.fr/recherche/rncp/40573/>.
