# Brice Perrout

Étudiant ingénieur en fin de cursus à IMT Atlantique, entre IA appliquée et développement logiciel.
Ce qui m'intéresse : les systèmes multi-agents qu'on peut mesurer et garder sous contrôle, et le code qui
reste lisible quand un projet grossit.

## Projets

### [ai-hedge-fund](https://github.com/briceperrout/ai-hedge-fund) : des agents LLM sous contrôle
Un modèle XGBoost propose des trades, un comité d'agents LLM (Bull, Bear et CRO, orchestrés par
LangGraph) peut les bloquer, et seul du code Python déterministe passe à l'exécution. Les sorties des LLM
sont validées par Pydantic, la mémoire passe par Qdrant (RAG), et une expérience contrôlée compare le
comité à un veto tiré au hasard. 138 tests, dont des tests contre les fuites temporelles.
`Python` `LangGraph` `LangChain` `Ollama` `Qdrant` `XGBoost` `Optuna` `pytest` `GitHub Actions`

### [sp500-10k-outperformance](https://github.com/briceperrout/sp500-10k-outperformance) : du ML sur 6 000 rapports annuels
Une action du S&P 500 bat-elle l'indice l'année qui suit son 10-K ? Cible en z-score par année,
variables de prix antérieures au rapport, walk-forward annuel (LogReg, XGBoost) et clustering KMeans de
styles. J'ai ensuite relu l'évaluation pour la corriger (test sur toute l'année, embargo, clusters
appris sans regarder le test). Verdict : une AUC de 0,52. Projet d'équipe du cours « Introduction to AI »
(IMT Atlantique).
`Python` `scikit-learn` `XGBoost` `KMeans` `pandas` `Hugging Face datasets`

### [Plan Patrimoine](https://github.com/briceperrout/Portfolio) : une application web complète ([démo](https://briceperrout.github.io/Portfolio/))
Un simulateur patrimonial, fiscal et retraite pour les épargnants français. C'est une PWA local-first :
les calculs restent dans le navigateur, la synchronisation est chiffrée de bout en bout (AES-GCM), et
l'API est prévue pour un Cloudflare Worker. Plus de 3 000 vérifications automatisées.
`JavaScript (ES modules)` `PWA` `Web Crypto` `Cloudflare Workers` `Python`

### Contribution open source à [JabRef](https://github.com/JabRef/jabref)
JabRef est un gestionnaire de références bibliographiques en Java (JavaFX). En équipe, sur le fork
[PaulaAlvarado16/jabref](https://github.com/PaulaAlvarado16/jabref), on a travaillé sur la
réinitialisation des préférences d'affichage des noms ([issue #14412](https://github.com/JabRef/jabref/issues/14412),
[PR #14494](https://github.com/JabRef/jabref/pull/14494)), avec la revue des mainteneurs, Checkstyle et OpenRewrite.
`Java` `JavaFX` `Gradle` `Git (fork, rebase, revue de code)`

## Outils
Python · Java · JavaScript · LangGraph / LangChain · scikit-learn · XGBoost · PyTorch · SQL · Git · GitHub Actions
