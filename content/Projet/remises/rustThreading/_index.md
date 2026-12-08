+++
title = "Au cœur des threads avec Rust"
weight = 1
[params]
author = 'Simon Daigneault'
+++

> [!info]
> Projet fait par Simon Daigneault.
> Ce projet a été produit par une source 100 % organique (moi), de la recherche à l'implémentation jusqu'à l'écriture. Aucune IA n'a été utilisée en dehors de la Veille technologique, des petites animations visuelles et de la correction des fautes de français.

## Présentation du projet

Ce projet vise à offrir une compréhension approfondie et une solide intuition du fonctionnement interne des threads jusqu'à l'interaction avec le système d'exploitation en utilisant Rust. À travers ce contenu, vous explorerez les mécanismes bas niveau utilisés pour gérer l'exécution simultanée. L'objectif est de survoler ces concepts en gardant seulement l'essentiel pour rester dans un nombre de mots raisonnable, le tout appuyé par des exercices progressifs.

## Ce projet s'adresse à qui ?

Ce projet s'adresse à ceux voulant bâtir une intuition sur comment un programme gère plusieurs fils d'exécution (threads) en parallèle et apprendre les techniques de base pour sécuriser le partage de données à travers ces threads.

Une compréhension de la syntaxe de Rust est bien évidemment un atout ; par contre, beaucoup de concepts vus s'appliquent à d'autres langages comme C++, dont Rust tire son modèle de mémoire. Le chapitre 3 spécifiquement n'est pas propre à un langage puisqu'il parle de la `libc` sur Linux.

Pour former une fondation de base solide en Rust, je recommande personnellement de lire le livre [The Rust Programming Language](https://doc.rust-lang.org/book/).

## Dans ce projet, vous allez apprendre

- La base du multi-threading en Rust
- Le partage de données modifiables par plusieurs threads avec `Arc` et `Mutex`
- Les variables atomiques et l'effet du _memory ordering_ sur les optimisations de compilateur
- L'utilisation de threads en appelant les syscalls Futex de `libc` sous Linux

## Séparation du contenu

Le contenu est séparé en 3 parties :

1. Veille technologique
2. Notes de cours/
3. Ateliers pratiques/

> [!info]
> L'étendue de ce projet est contrainte par une limite de mots et de temps. Pour le maximum d'étendue sur les sujets abordés, je recommande fortement de lire la source principale des informations sur [Rust Atomics and Locks](https://mara.nl/atomics/#:~:text=Shared%20Ownership%20and%20Reference%20Counting.%20Statics.%20Leaking.,Example%3A%20Stop%20Flag.%20Example%3A%20Progress%20Reporting.%20Synchronization.).

[Veille technologique](veille_techno)
