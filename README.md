# Brice Perrout

Étudiant ingénieur en fin de cursus (IMT Atlantique · Polytechnique Montréal), entre IA appliquée et développement logiciel.
Ce qui m'intéresse : les systèmes multi-agents qu'on peut mesurer et contrôler, et le code qui reste lisible quand le projet grossit.

## Projets

### [ai-hedge-fund](https://github.com/briceperrout/ai-hedge-fund) · système multi-agents sous contrôle
Un modèle XGBoost propose des trades, un comité d'agents LLM (Bull, Bear, CRO orchestrés par **LangGraph**) peut les bloquer,
et du code Python déterministe garde seul la main sur l'exécution. Sorties des LLM validées par **Pydantic**, mémoire **Qdrant** (RAG),
expérience contrôlée contre un veto aléatoire, 138 tests dont des tests anti-fuite temporelle.
`Python` `LangGraph` `LangChain` `Ollama` `Qdrant` `XGBoost` `Optuna` `pytest` `GitHub Actions`

### [sp500-10k-outperformance](https://github.com/briceperrout/sp500-10k-outperformance) · ML sur 6 000 rapports annuels
Une action du S&P 500 bat-elle l'indice l'année qui suit son 10-K ? Cible en z-score par année, variables de prix
antérieures au rapport, walk-forward annuel (LogReg, XGBoost), clustering KMeans de styles. Puis relecture de
l'évaluation : test sur toute l'année, embargo, clusters appris sans regarder le test. Résultat honnête : AUC 0,52.
Projet d'équipe, cours « Introduction to AI » (IMT Atlantique).
`Python` `scikit-learn` `XGBoost` `KMeans` `pandas` `Hugging Face datasets`

### [Plan Patrimoine](https://github.com/briceperrout/Portfolio) · application web complète · [▶ démo](https://briceperrout.github.io/Portfolio/)
Simulateur patrimonial, fiscal et retraite pour les épargnants français : PWA local-first, chiffrement de bout en bout
(AES-GCM), Cloudflare Worker en production, plusieurs centaines de vérifications automatisées.
`JavaScript (ES modules)` `PWA` `Web Crypto` `Cloudflare Workers` `Python`

### Contribution open source · [JabRef](https://github.com/JabRef/jabref)
Gestionnaire de références bibliographiques en Java (JavaFX). Travail en équipe sur le fork
[PaulaAlvarado16/jabref](https://github.com/PaulaAlvarado16/jabref) : correction de la réinitialisation des préférences
d'affichage des noms ([issue #14412](https://github.com/JabRef/jabref/issues/14412), [PR #14494](https://github.com/JabRef/jabref/pull/14494)),
avec revue des mainteneurs, Checkstyle et OpenRewrite.
`Java` `JavaFX` `Gradle` `Git (fork, rebase, revue de code)`

## Outils
Python · Java · JavaScript · LangGraph / LangChain · scikit-learn · XGBoost · PyTorch · SQL · Git · GitHub Actions
