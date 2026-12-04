+++
title = "Notes de cours"
weight = 2
+++

## Introduction

Dans le monde du developement moderne, beaucoup de languages de programation semblent chercher a cacher le plus possible les interaction bas niveau que nos programmes fond. C'est avec plusieurs couches d'abstraction que parfois, toute comprehension de ce que notre programe fait vraiment est perdu. Le multi-threading en est victime et pourtant, il peut etre bien avantageux de le maitriser.

## Chapitre 1. Les threads {#threads #chap1}

> [!INFO]
> Cette section explique ce qu'est un `thread`, pourquoi l'utiliser et la contrainte principale.
> Les sujets abordee sont la difference entre la `concurence` et le `paralellisme` et les `data races`. Sentez vous alaise de sauter ce chapitre si vous comprenez deja bien ces concepts.

Fondamentalement un fil d'execution (ou [thread](#threads)) est la plus petite sequence d'instructions programees qui peut etre geree independamment par un ordonnanceur. Tout programme commence son execution par un thread principale qui peut a son tour en lancer (spawn) d'autre.

### L'utilite des threads

Sachant que chaque [thread](#threads) peut executer des instructions, il peut etre avantageux de les faire rouler en meme temps pour ameliorer les performances de notre programme, cependant, un probleme majeure survient lorque eventuellement, 2 [threads](#threads) veulent acceder a la meme donnee. Ce concept s'apelle une `data race` et arrive quand un [thread](#threads) essaye de lire une donne qui est entrein d'etre ecrite pas un autre [thread](#threads) ce qui peut causer de la corruption memoire, un crash ou un `comportement non-defini`.

{{< data_race_byte >}}

Il y a plusieurs facon de remedier a ce probleme qui on chacuns leurs pour et contre, mais font ultimement tous la meme chose, ils empeche les [threads](#threads) etranger de lire une donnee qui est entrein d'etre ecrite. Nous alons les voir dans le [chapitre 2](#chap2)

Avant de passer au prochain chapitre, il est bon de mentioner les 2 different types de threads. Le contexte dans lequels ils sont prefere sera aborder dans un chapitre future, mais voici leurs concept general.

### Les threads paralelle

C'est le concept de ce type de [thread](#threads) qu'on peut intuitivement avoir en tete; Un processus qui peut rouler simultanement d'un autre avec des ressources independantes. Ils appartienne chacun a leurs propre coeur du CPU et ont donc access a leurs propre ensemble de registres. Il est bien de mentioner qu'un coeur peut avoir plus d'un [thread](#threads). Ils sont ainsi accepssible seulement en les demandant au systeme d'exploitations et sont limite.

### Les threads concurent

Le concept de la concurence peut etre imaginer comme un chef preparant plusieurs repats. Au lieu de donner l'attention complete a une seule preparation de repat, le chef peut alterner entre chaque pour les faires avancer peu a peu en alternance. C'est exactement ce que fond des [threads](#threads) concurent, ils se partage tout les meme ressources et sont execute en alternance. L'alternance se fait tellement rapidement qu'elle donne l'ilusion du paralellisme. Le processus qui les gere s'appelle un `Runtime asynchrone` dont nous allon aborder plus tard.

## Chapitre 2. L'atomicite et les mutex {#chap2}

Peut importe la technique que vous utilisez pour avoir `l'access exclusif` a une donnee, quelque part, elle utilise une variable `atomique`. Une variable est `atomique` lorsquelle guarantie une operation indivisible, ce qui veut dire qu'elle s'execute au complet d'un seul coup ou pas du tout sans exposer les etats entre. Les atomics sont exposees par le systeme d'exploitation puisque c'est le CPU qui est en charge de l'inforcer. En `Rust`, il en existe plusieurs type, mais dans ce projet, nous allons utiliser le `AtomicU64` et le `AtomicBool`;

```rs
use std::sync::atomic::Ordering::Relaxed;
use std::sync::atomic::{AtomicBool, AtomicU64};

fn main() {
    let bool = AtomicBool::new(false);
    let num = AtomicU64::new(0);

    bool.store(true, Relaxed); //store insert la valeur true
    num.store(1, Relaxed); //store insert la valeur 1

    assert_eq!(bool.load(Relaxed), true); //load lit la valeure
    assert_eq!(num.load(Relaxed), 1);
}
```

Dans ce projet, nous allons utiliser `Ordering::Relaxed`, mais nous allons voir la difference dans un prochain chapitre.
