+++
title = "Introduction"
weight = 1
+++

## Les threads

Dans le monde du développement moderne, beaucoup de langages de programmation semblent chercher à cacher le plus possible les interactions bas niveau que nos programmes font. C'est avec plusieurs couches d'abstraction que parfois, toute compréhension de ce que notre programme fait vraiment est perdue. Le multi-threading en est victime et pourtant, il peut être bien avantageux de le maîtriser.

> [!INFO]
> Cette section explique ce qu'est un `thread`, pourquoi l'utiliser et la contrainte principale.
> Les sujets abordés sont la différence entre un `user-level` thread et un `kernel-level` thread, les `data races` et comment initialiser un projet Rust. Sentez-vous à l'aise de sauter directement au [Chapitre 1.](chap1) si vous comprenez déjà bien ces concepts. Un Dockerfile est fourni à la fin de l'introduction pour suivre dans un conteneur Rust si vous ne l'avez pas installé sur votre machine et pour les syscalls Linux que nous allons voir.

Fondamentalement, un fil d'exécution (ou thread) est la plus petite séquence d'instructions programmées qui peut être gérée indépendamment par un ordonnanceur. Tout programme commence son exécution par un thread principal qui peut à son tour en lancer (_spawn_) d'autres.

### L'utilité des threads

Sachant que chaque thread peut exécuter des instructions, il peut être avantageux de les faire rouler en même temps pour améliorer les performances de notre programme ; cependant, un problème majeur survient lorsque éventuellement, 2 threads veulent accéder à la même donnée. Ce concept s'appelle une data race et arrive quand un thread essaie de lire une donnée qui est en train d'être écrite par l'autre, ce qui peut causer de la corruption mémoire, un crash ou un comportement non défini (_undefined behavior_).

{{< data_race_byte >}}

Il y a plusieurs façons de remédier à ce problème qui ont chacune leurs pour et contre que nous allons voir plus tard, mais ultimement, elles empêchent toutes les threads étrangers de lire une donnée qui est en train d'être écrite.

Il y a 2 types de threads différents : ceux _user-level_ et ceux _kernel-level_. Le contexte dans lequel ils sont préférés sera abordé dans un chapitre futur, mais voici leur concept général.

### Les kernel-level threads {#OS_Thread}

C'est ce concept qu'on peut intuitivement avoir en tête : un processus qui peut rouler simultanément d'un autre avec des ressources indépendantes. Cette exécution simultanée est dite parallèle. Ils appartiennent chacun à leur propre cœur du CPU et ont donc accès à leur propre ensemble de registres. Il est bien de mentionner qu'un cœur peut avoir plus d'un thread. Ils sont ainsi accessibles seulement en les demandant au système d'exploitation et sont limités. Pour le restant du projet suivant cette intro, ils seront référés simplement en tant que _thread_.

### Les user-level threads {#Async_task}

Comparé aux _kernel-level_ threads, ceux-ci ne roulent pas en parallèle les uns des autres et se partagent un seul _kernel-level_ thread. Leur exécution est dite concurrente ou asynchrone, mais pas parallèle, puisqu'ils roulent 1 après l'autre, avançant progressivement leur tâche pour ensuite redonner ou _yield_ l'exécution à un autre _user-level_ thread. Cette alternance est gérée par un _asynchronous runtime_. La bibliothèque standard de Rust n'a délibérément pas d'_asynchronous runtime_ d'inclus, mais plusieurs sont disponibles à travers des _crates_ comme Tokio. Nous n'allons pas utiliser ce type de thread dans le projet, mais c'est bien de les connaître.

### Dockerfile Rust de base

```Dockerfile
FROM rust:slim

# Install man pages for futex
RUN rm -f /etc/dpkg/dpkg.cfg.d/docker /etc/dpkg/dpkg.cfg.d/excludes \
    && apt-get update && apt-get install -y --no-install-recommends \
        man-db \
        manpages-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

CMD ["bash"]
```

Vous pouvez utiliser ce Dockerfile Rust pour suivre les ateliers.
Si vous préférez l'installer sur votre machine, un guide est disponible sur [installation](https://doc.rust-lang.org/book/ch01-01-installation.html).
Sachez en revanche que le Chapitre 3 s'applique à Linux uniquement.

Pour créer un nouveau projet Rust, entrez dans un terminal `cargo new new-project`.
Pour compiler et rouler votre code dans `/src/main.rs`, faites `cargo run`.

### [Chapitre 1. Le multi-threading en Rust](./chap1)
