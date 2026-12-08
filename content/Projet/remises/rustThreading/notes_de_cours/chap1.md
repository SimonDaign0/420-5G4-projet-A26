+++
title = "Chapitre 1. Multi-threading"
weight = 2
+++

## Le multi-threading en Rust

En Rust, un nouveau thread est spawné en utilisant `std::thread::spawn` qui prend en paramètre une fonction à exécuter. Ce thread s'exécute jusqu'à ce que la fonction retourne.

```rs
use std::thread;

fn main() {
    thread::spawn(f);
    thread::spawn(f);

    println!("fin du thread principal");
}

fn f() {
    let id = thread::current().id();
    println!("exécution du thread {:?}", id);
}
```

Si on roule ce code, il est possible de constater que les threads spawnés n'affichent pas leur contenu.

```console
fin du thread principal
```

Ce qui est arrivé dans cet exemple est que le thread principal a quitté le programme avant même que les autres aient fini leur exécution.
Pour s'en assurer, il faut s'assurer de joindre nos threads avant la fin de notre programme.

```rs
    let h1 = thread::spawn(f);
    let h2 = thread::spawn(f);

    h1.join().unwrap();
    h2.join().unwrap();
    println!("fin du thread principal");
```

`thread::spawn` retourne `std::thread::JoinHandle<T>` qui peut être utilisé pour garder une référence au thread. Ce handle peut ensuite appeler .join() qui retourne `std::thread::Result` contenant l'erreur du thread s'il a paniqué.

Si on ré-exécute notre programme, cette fois-ci l'affichage est complet :

```console
exécution du thread ThreadId(3)
exécution du thread ThreadId(2)
fin du thread principal
```

Il est important de constater que l'exécution des threads n'est en aucun cas garantie d'être faite dans l'ordre dans lequel ils ont été spawnés. En ré-exécutant le même code, on peut très bien aussi voir l'inverse comme affichage :

```console
exécution du thread ThreadId(2)
exécution du thread ThreadId(3)
fin du thread principal
```

## Utilisation de closures

Généralement, il est plus courant de passer une closure à un thread au lieu d'une fonction, ce qui nous permet de capturer des valeurs à l'intérieur.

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

L'attribut `move` déplace la variable numbers à l'intérieur de la closure, ce qui nous empêche de l'utiliser dans le scope d'origine. Si on essaie de l'utiliser, le compilateur nous retourne cette erreur :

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

Il est aussi possible de déplacer une référence de la valeur avec `std::thread::scope`, ce qui permet d'en garder la propriété et de l'emprunter seulement pour la durée du scope.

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

Bon, déplacer une référence est bien pour afficher une valeur à l'écran, mais il peut arriver qu'on veuille que 2 threads se partagent la propriété d'une valeur pour pouvoir la modifier. Nous avons vu dans [introduction](./intro/#data-race) que de partager une valeur peut mener à une data race, mais il est possible de mettre des contraintes à nos threads pour l'empêcher. Le compilateur ne nous laisse pas simplement partager un simple pointeur vers la valeur à cause de la manière dont la mémoire est détruite à la fin du scope dans lequel elle appartient. Si un thread contenait un simple pointeur et roulait plus longtemps que le scope qui l'a spawné, il contiendrait un pointeur vers une valeur droppée et causerait un undefined behavior. C'est pour régler ce problème que `std::sync::Arc` existe. Ce smart pointer contient la valeur en question en plus d'un compteur atomique qui s'incrémente chaque fois que le pointeur est cloné et se décrémente chaque fois qu'un clone est détruit. Ainsi, la valeur peut seulement être détruite lorsque le dernier scope l'utilisant décide de la drop. Le fait que le compteur est atomique est important et nous allons en parler davantage dans un prochain chapitre.

Pour créer plusieurs références avec Arc, on veut cloner la référence.

```rs
use std::sync::Arc;
use std::thread;

fn main() {
    let vec = Arc::new(vec![1, 2, 3]);
    let vec_clone = Arc::clone(&vec);

    thread::spawn(move || {
        println!("vec_clone: {:?}", vec_clone.as_ptr());
    })
    .join()
    .unwrap();

    println!("vec: {:?}", vec.as_ptr());
}
```

Malgré le fait qu'on utilise .clone() sur la variable vec, les deux pointent exactement vers la même adresse mémoire.

```console
vec_clone: 0x56323be11d50
vec: 0x56323be11d50
```

Bien que la valeur puisse maintenant être envoyée à travers plusieurs threads, rien n'empêche ces threads de causer une data race. Pour s'assurer de la sécurité de notre valeur même en étant accédée par plusieurs threads, nous pouvons enrober notre valeur dans un Mutex.

## Mutex

Le Mutex (Mutual exclusion) est la solution la plus standard dans beaucoup de langages pour gérer l'accès exclusif par les threads, et dans Rust, il est importé avec `std::sync::Mutex`. Pour l'utiliser, il implémente une fonction .lock() qui retourne un `std::sync::MutexGuard`, ce qui garantit l'accès exclusif à la valeur. Quand le scope contenant la garde finit, elle est droppée et un autre thread peut s'en emparer. Voici un exemple avec 10 threads incrémentant chacun un nombre initialisé à 0 de 10.

```rs
use std::sync::Mutex;
use std::thread;

fn main() {
    let num = Mutex::new(0);

    for _ in 0..10 {
        thread::scope(|s| {
            s.spawn(|| {
                let mut guard = num.lock().unwrap();
                for _ in 0..10 {
                    *guard += 1;
                }
                // la garde est droppée ici
            });
        });
    }
    println!("résultat : {}", num.into_inner().unwrap());
}
```

```console
résultat : 100
```

```rs
use std::sync::Mutex;
use std::thread;

fn main() {
    let num = Mutex::new(0);

    for _ in 0..10 {
        thread::scope(|s| {
            s.spawn(|| {
                let mut guard = num.lock().unwrap();
                for _ in 0..10 {
                    *guard += 1;
                }
                // la garde est droppée ici
            });
        });
    }
    println!("résultat : {}", num.into_inner().unwrap());
}
```

Malgré le fait que le partage d'un Mutex simple marche dans un `std::thread::scope`, garder le scope ouvert pour notre programme au complet devient très difficile quand la complexité augmente et est généralement remplacé par Arc<Mutex<T>>. Voici le même exemple, cette fois-ci enrobé d'un Arc.

```rs
    let mut handles = Vec::new();

    for _ in 0..10 {
        let num = Arc::clone(&num);
        handles.push(thread::spawn(move || {
            for _ in 0..10 {
                let mut guard = num.lock().unwrap();
                *guard += 1;
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("résultat : {:?}", num.lock().unwrap());

```

Nous allons voir ce qui se passe à l'intérieur d'un mutex après avoir vu les Atomics, mais en bref, un mutex commence unlocked. Puis, un premier thread demande la garde, ce qui le lock. Ensuite, alors que le premier thread détient encore la garde, le deuxième thread va alors mettre son exécution en pause (sleep) jusqu'à ce que le mutex le réveille en lui donnant la garde, et ainsi de suite.

{{< mutex >}}

Notez que l'ordre dans lequel un mutex donne la garde n'est pas garanti d'être le même que celui dans lequel elle a été demandée. Un thread qui ne drop jamais la garde va stopper l'exécution de tous les autres threads la demandant. Il y a aussi un phénomène qui s'appelle un deadlock qui arrive quand deux threads attendent la garde que chacun d'eux détient. Voyons un exemple en envoyant des mutex partagés dans nos threads avec un Arc.

```rs
use std::sync::{Arc, Mutex};
use std::thread::{self, sleep};
use std::time::Duration;

fn main() {
    let a = Arc::new(Mutex::new(0));
    let b = Arc::new(Mutex::new(0));

    let a_cl = Arc::clone(&a);
    let b_cl = Arc::clone(&b);

    let mut handles = Vec::new();

    handles.push(thread::spawn(move || {
        let a_guard = a.lock().unwrap();
        sleep(Duration::from_secs(1));
        let b_guard = b.lock().unwrap();
    }));

    handles.push(thread::spawn(move || {
        let b_guard = b_cl.lock().unwrap();
        sleep(Duration::from_secs(1));
        let a_guard = a_cl.lock().unwrap();
    }));

    for handle in handles {
        handle.join().unwrap();
    }
}
```

Si on roule ce programme, on réalise qu'il ne termine jamais. Thread 1 prend `a_guard`, attend 1 seconde et demande `b_guard`. Le problème est que dans cette seconde d'attente, thread 2 prend `b_guard` et demande `a_guard`. Donc en gros, thread 1 bloque `a_guard` et attend après `b_guard` pour la libérer. Par contre, `b_guard` ne va jamais être disponible puisque thread 2 attend après `a_guard` pour libérer `b_guard`. Les 2 threads attendent donc indéfiniment l'un après l'autre.

Pour mieux digérer l'information, un petit atelier nous attend pour tester les nouvelles compétences acquises.

### [Atelier 1. Gestionnaire d'événements](../ateliers/at1)

### [Chapitre 2. Les atomics](./chap2)
