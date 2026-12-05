+++
title = "Introduction"
weight = 1
+++

## Les threads {#threads}

Dans le monde du developement moderne, beaucoup de languages de programation semblent chercher a cacher le plus possible les interaction bas niveau que nos programmes fond. C'est avec plusieurs couches d'abstraction que parfois, toute comprehension de ce que notre programe fait vraiment est perdu. Le multi-threading en est victime et pourtant, il peut etre bien avantageux de le maitriser.

> [!INFO]
> Cette section explique ce qu'est un `thread`, pourquoi l'utiliser et la contrainte principale.
> Les sujets abordee sont la difference entre la `concurence` et le `paralellisme` et les `data races`. Sentez vous alaise de sauter directement a la section [declaration](#declaration) si vous comprenez deja bien ces concepts.

Fondamentalement un fil d'execution (ou `thread`) est la plus petite sequence d'instructions programees qui peut etre geree independamment par un ordonnanceur. Tout programme commence son execution par un thread principale qui peut a son tour en lancer (spawn) d'autre.

### L'utilite des threads

Sachant que chaque [thread](#threads) peut executer des instructions, il peut etre avantageux de les faire rouler en meme temps pour ameliorer les performances de notre programme, cependant, un probleme majeure survient lorque eventuellement, 2 [threads](#threads) veulent acceder a la meme donnee. Ce concept s'apelle une `data race` et arrive quand un [thread](#threads) essaye de lire une donne qui est entrein d'etre ecrite pas un autre [thread](#threads) ce qui peut causer de la corruption memoire, un crash ou un `comportement non-defini`.

{{< data_race_byte >}}

Il y a plusieurs facon de remedier a ce probleme qui on chacuns leurs pour et contre, mais font ultimement tous la meme chose, ils empeche les [threads](#threads) etranger de lire une donnee qui est entrein d'etre ecrite. Nous alons les voir dans le [chapitre 1](./chap1)

Nous allons mentioner 2 type de [threads](#threads) differents. Le contexte dans lequels ils sont prefere sera aborder dans un chapitre future, mais voici leurs concept general.

### Les threads paralelle {#OS_Threads}

C'est le concept de ce type de [thread](#threads) qu'on peut intuitivement avoir en tete; Un processus qui peut rouler simultanement d'un autre avec des ressources independantes. Ils appartienne chacun a leurs propre coeur du CPU et ont donc access a leurs propre ensemble de registres. Il est bien de mentioner qu'un coeur peut avoir plus d'un [thread](#threads). Ils sont ainsi accepssible seulement en les demandant au systeme d'exploitations et sont limite. Pour le restant du projet, ils seront refere en tant que `OS threads`.

### Les threads concurent {#Async_task}

Le concept de la concurence peut etre imaginer comme un chef preparant plusieurs repats. Au lieu de donner l'attention complete a une seule tache, le chef peut alterner entre chaque pour les faires avancer peu a peu en alternance. C'est exactement ce que fond des [threads](#threads) concurent (ou `asynchrones`), ils se partage tout les meme ressources et sont execute en alternance. L'alternance se fait tellement rapidement qu'elle donne l'ilusion du paralellisme. Le processus qui les gere est un `Async Runtime` dont nous allon aborder plus tard. Pour le restant du projet, ils seront refere en tant que `Async task`.

### declaration {#declaration}

Vu que la `std` n'a pas de `Async Runtime` de base, nous allon commencer par les [OS Threads](#OS_Threads) avec `std::thread::spawn`

```rs
use std::thread::spawn;
use std::{thread::sleep, time::Duration};

fn main() {
    spawn(|| f(1));
    spawn(|| f(2));

    sleep(Duration::from_secs(2));
}

fn f(num: usize) {
    for n in 0..5 {
        println!("thread {}: {}", num, n);
        sleep(Duration::from_secs(1));
    }
}
```

En executant le programme, vous avez peut-etre remarque que l'ordre d'affichage change, en effect, nous n'avons aucun controle sur l'ordre d'execution des threads et peut etre different a chaque execution. Ceci est l'affichage que j'ai eu en roulant le code .. mais l'ordre peut etre different pour vous.

```console
thread 1: 0
thread 2: 0
thread 2: 1
thread 1: 1
thread 2: 2
thread 1: 2
```

Vous avez peut-etre aussi remarque qu'ils manque des affichages. La raison est que par defaut, le main thread n'attend pas que les autres aient fini leurs execution avant de mettre fin au programme, pour les attendre, ils faut capturer leurs `handle` et les joindre a la fin de notre programme

```rs
fn main() {
    let h1 = spawn(|| f(1));
    let h2 = spawn(|| f(2));

    sleep(Duration::from_secs(2));

    h1.join().unwrap();
    h2.join().unwrap(); // attend la fin de l'execution du premier spawn avant de passer a la suite
// fin du programe
}
```
