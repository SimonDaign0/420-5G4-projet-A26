+++
title = "Introduction"
weight = 1
+++

## Les threads

Dans le monde du developement moderne, beaucoup de languages de programation semblent chercher a cacher le plus possible les interaction bas niveau que nos programmes fond. C'est avec plusieurs couches d'abstraction que parfois, toute comprehension de ce que notre programe fait vraiment est perdu. Le multi-threading en est victime et pourtant, il peut etre bien avantageux de le maitriser.

> [!INFO]
> Cette section explique ce qu'est un `thread`, pourquoi l'utiliser et la contrainte principale.
> Les sujets abordee sont la difference entre un `user-level` thread et un `kernel-level` thread et les `data races`. Sentez vous alaise de sauter directement au [Chapitre 1.](chap1) si vous comprenez deja bien ces concepts.

<span id="thread"></span>
Fondamentalement un fil d'execution (ou thread) est la plus petite sequence d'instructions programees qui peut etre geree independamment par un ordonnanceur. Tout programme commence son execution par un thread principale qui peut a son tour en lancer (spawn) d'autre.

### L'utilite des threads

<span id="data-race"></span>
Sachant que chaque [thread](#thread) peut executer des instructions, il peut etre avantageux de les faire rouler en meme temps pour ameliorer les performances de notre programme, cependant, un probleme majeure survient lorque eventuellement, 2 [threads](#thread) veulent acceder a la meme donnee. Ce concept s'apelle une `data race` et arrive quand un essaye de lire une donne qui est entrein d'etre ecrite pas l'autre ce qui peut causer de la corruption memoire, un crash ou un comportement non-defini (undefined behavior).

{{< data_race_byte >}}

Il y a plusieurs facon de remedier a ce probleme qui on chacuns leurs pour et contre que nous allons voir plus tard, mais ultimement, ils empeche tous les [threads](#thread) etranger de lire une donnee qui est entrein d'etre ecrite.

Il y a 2 type de [threads](#thread) differents ceux `user-level` et ceux `kernel-level`. Le contexte dans lequels ils sont prefere sera aborder dans un chapitre future, mais voici leurs concept general.

### Les kernel-level threads {#OS_Thread}

C'est ce concept qu'on peut intuitivement avoir en tete; Un processus qui peut rouler simultanement d'un autre avec des ressources independantes. Cette execution simultanee est dite `paralelle`.Ils appartienne chacun a leurs propre coeur du CPU et ont donc access a leurs propre ensemble de registres. Il est bien de mentioner qu'un coeur peut avoir plus d'un [thread](#thread). Ils sont ainsi accepssible seulement en les demandant au systeme d'exploitations et sont limite. Pour le restant du projet suivant cette intro, ils seront refere simplement en tant que `thread`.

### Les user-level threads {#Async_task}

Compare au `kernel-level` threads, ceux-ci ne roulent pas en paralelle les un des autres et se partage un seul `kernel-level` thread. Leurs execution est dite `concurente` ou `asynchrone`, mais pas `paralelle` puisqu'ils roulent 1 apres l'autre, avancant progressivement leurs tache pour ensuire redonner ou `yield` l'execution a un autre `user-level` thread. Cette alternance est geree par un `Asyncronous Runtime`. La Rust standard library n'a deliberement pas de `Asyncronous Runtime` d'inclu, mais plusieurs sont disponible a travers des crates comme `Tokio`. Pour le restant du projet suivant cette intro, ces threads seront refere en tant que `Async task`.
