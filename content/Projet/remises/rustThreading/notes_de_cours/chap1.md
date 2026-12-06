+++
title = "Chapitre 1"
weight = 2
+++

## Chapitre 1. Le multi-threading en Rust

En rust, un nouveau thread est spawned en utilisant `std::thread::spawn` qui prend en parametre un fonction a executer. Ce thread execute jusqua ce que la fonction retourne.

```rs
use std::thread;

fn main() {
    thread::spawn(f);
    thread::spawn(f);

    println!("fin du thread principale");
}

fn f() {
    let id = thread::current().id();
    println!("execution du thread {:?}", id);
}
```

Si on roule ce code, il est possible de constater que les spawned threads n'affiche pas leurs contenu.

```console
fin du thread principale
```

Ce qui est arrive dans cet exemple est que le thread princiaple a quitter le programme avant meme que les autres aient fini leurs execution.
Pour s'en assurer, il faut s'assurer de `joindre` nos threads avant la fin de notre programme.

```rs
    let h1 = thread::spawn(f);
    let h2 = thread::spawn(f);

    h1.join().unwrap();
    h2.join().unwrap();
    println!("fin du thread principale");
```

`thead::spawn` retourne `std::thread::JoinHandle<()>` qui peut etre utilise pour garder une reference au thread. Cette handle peut ensuite appeler `.join()` qui retourne `std::thread::Result` contenant l'erreure du thread s'il a paniquer.

Si on re-execute notre programe, cette fois-ci l'affichage est compelete

```console
execution du thread ThreadId(3)
execution du thread ThreadId(2)
fin du thread principale
```

Il est important de constater que l'execution des threads n'est en aucun cas guaranti d'etre fait dans l'ordres qu'ils on ete spawned. Re-executant le meme code, on peut tres bien aussi voir l'inverse comme affichage

```console
execution du thread ThreadId(2)
execution du thread ThreadId(3)
fin du thread principale
```

## Utilisation de closures

generalement il est plus courant de passer une closure a un thread au lieu d'une fonction ce qui nous permet de capturer des valeurs a l'interieur.

```rs
    let numbers = vec![1, 2, 3];

    thread::spawn(move || {
        for n in &numbers {
            println!("{}", n);
        }
    })
    .join()
    .unwrap();
```

l'arribut `move` déplace la variable numbers a l'interieure de la closure ce qui nous empeche de l'utiliser dans le `scope` d'origine. Si on essaye de l'utiliser, le compilateur nous retourne cette erreure

```rs
    /* snip */

    let first = numbers.first();
```

```console
error[E0382]: borrow of moved value: `numbers`
    --> src/main.rs:14:17
     |
   4 |     let numbers = vec![1, 2, 3];
     |         ------- move occurs because `numbers` has type `Vec<i32>`, which does not implement the `Copy` trait
   5 |
   6 |     thread::spawn(move || {
     |                   ------- value moved into closure here
   7 |         for n in &numbers {
     |                   ------- variable moved due to use in closure
...
  14 |     let first = numbers.first();
     |                 ^^^^^^^ value borrowed here after move
```

Il est aussi possible de déplacer une reference de la valeur avec `std::thread::scope` ce qui permet d'en garder la propriete et de l'emprunter seulement pour la duree du `scope`. Par contre, nous n'allons pas l'utiliser dans le projet.

```rs
use std::thread;

fn main() {
    let mut numbers = vec![1, 2, 3];

    thread::scope(|s| {
        s.spawn(|| {
            for n in &numbers {
                println!("{}", n);
            }
        });
    });

    numbers.push(4);
}
```

## Arc

Bon, déplacer une reference est bien pour afficher une valeur a l'ecran, mais il peut arriver qu'on veuille que 2 theads se partage l'appartenance d'une valeur pour pouvoir la modifier. Nous avons vu dans [introduction](./intro/#data-race) que de partager une valeur peut mener a une `data race`, mais il est possible de mettre des contraintes a nos threads pour l'empecher. Le compilateur ne nous laisse pas simplement partager un simple pointeur vers la valeur a cause de la maniere que la memoire est detruite a la fin du `scope` dans laquelle elle appartient. Si un thread contenais un simple pointeur et roulais plus longtemps que le scope qui l'a spawn, il contiendrait un pointeur vers une valeur dropped et causerais du undefined-behavior. C'est pour regler ce probleme que `std::sync::Arc` existe. Ce `smart pointer` counter la valeur en question en plus d'un compteur `atomique` qui incremente chaque fois que le pointeur est clone et decremente chaque fois qu'un clone est detruit. Ainsi, la valeur peut seulement etre detruite lorque le dernier scope l'utilisant deside de la drop. Le fait que le compteur est `atomique` est important et nous allons en parler d'avantage dans un prochain chapitre.

Pour pour creer plusieur references mutables avec Arc, on veut cloner la reference.

```rs
use std::sync::Arc;
use std::thread;

fn main() {
    let vec = Arc::new(vec![1, 2, 3]);
    let vec_clone = Arc::clone(&vec);

    println!("vec: {:?}", vec.as_ptr());
    println!("vec_clone: {:?}", vec_clone.as_ptr());
}
```

Bien qu'on utilise .clone() sur la variable vec, les deux pointe exactement vers la meme valeur.

```console
vec: 0x56323be11d50
vec_clone: 0x56323be11d50
```

Bien que la valeur peut maintenant etre envoye a travers plusieurs threads, rien n'empeche ces threads de causer une `data race`. Pour s'assurer de la securiter de notre valeur meme en etant accede par plusieurs threads, nous pouvons enrober notre valeur avec avec un `Mutex` (Mutual exclusion).

## Mutex
