+++
title = "Atelier 1. Gestionnaire d'événements"
weight = 1
+++

## Gestionnaire d'événements

Dans ce cour atelier, nous allons utiliser 2 threads separer pour gerer un evenement utilisateur (entree dans la console) en meme temps d'incrementer un compteur sans blockage.

Commencon par demander a l'utilisateur d'entrer une touche avec `std::io::stdin` pour voir le compteur.

```rs
use std::io::{Write, stdin, stdout};

fn main() {
    let mut input = String::new();
    let mut counter = 0;

    loop {
        print!("Tappez Entrer pour voir le compteur: ");
        stdout().flush().unwrap();

        stdin().read_line(&mut input).unwrap();
        println!("compteur: {}", counter);
    }
}
```

```console
Tappez Entrer pour voir le compteur:
compteur: 0
Tappez Entrer pour voir le compteur:
compteur: 0
```

Notre programme attend l'entree utilisateur, la copie dans notre input String et puis imprime le ocmpteur a l'ecran. Par contre, le compteur n'augmente pas, ajouton +1 a chaque seconde. Aussi, considerant que `stdin().readline()` performe un append sur notre input String, on doit le clear a chaque iteration pour conserver seulement la derniere user input et ne pas faire grandir notre String indefiniment.

```rs
use std::thread::{self, sleep};
use std::time::Duration;

 loop {
        input.clear();

        print!("Tappez Enter pour voir le compteur: ");
        stdout().flush().unwrap();

        stdin().read_line(&mut input).unwrap();
        println!("compteur: {}", counter);

        sleep(Duration::from_secs(1));
        counter += 1;
    }
```

Notre compteur devrais maintenant s'afficher chaque seconde, mais nous avons un probleme, `stdin().read_line()` bloque le thread courant pour attendre l'entrer utilisateur ne met pas a jour le compteur. Pour regler ce probleme, nous pouvon bouger le compteur sur son propre thread.

```rs
use std::{
    io::{Write, stdin, stdout},
    sync::{Arc, Mutex},
    thread::{self, sleep},
    time::Duration,
};

fn main() {
    let counter = Arc::new(Mutex::new(0));

    let counter_cl = Arc::clone(&counter);
    thread::spawn(move || {
        loop {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
            sleep(Duration::from_secs(1));
        }
    });

    let mut input = String::new();
    loop {
        input.clear();

        print!("Tappez Enter pour voir le compteur: ");
        stdout().flush().unwrap();

        stdin().read_line(&mut input).unwrap();
        println!("compteur: {}", counter.lock().unwrap());
    }
}
```

tout semble en ordre et pourtant, quand on execute le code, notre entrer n'est pas pris en consideration. Regardons un peut ce que nous faison avec notre nouveau thread.

```rs
thread::spawn(move || {
        loop {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
            sleep(Duration::from_secs(1));
        }
    });
```

1. On rentre dans la boucle et prenons la guarde ce qui lock() le mutex.
2. On increment la valeur par 1.
3. on bloque le thread pendant 1 seconde et puis on recommence

L'erreur est que pendant la seconde qu'on bloque le thread, on ne drop pas la guarde donc notre autre thread ne peut pas y acceder. Une bonne habitude en utilisant des mutex pour eviter ce genre de situation est de drop la guarde aussitot qu'on ne l'utilise plus. Dans ce cas ci, nous avons 3 maniere de regler le probleme.

### Bouger le sleep

En mettant le sleep en avant de la guarde, elle est cree, incremente le compteur est est droped imediatement liberant la guarde

```rs
    loop {
            sleep(Duration::from_secs(1));
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
        }
```

### Reduire le scope

en placant {} autour de la partie utilisant notre guarde la fait drop ausitot que ce inner scope fini, soit juste avant le sleep.

```rs
    loop {
        {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
        }
            sleep(Duration::from_secs(1));
        }
```

### drop manuellement

Quand la valeur quite le scope, elle appelle implicitement la fonction `fn drop(T)`. Cette fonction peut aussi etre appele manuelement pour drop la valeur avant la fin de son scope

```rs
  loop {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
            drop(guard);

            sleep(Duration::from_secs(1));
        }
```

Si on execute le code a nouveau, on peut voir que la valeur s'incremente comme il le faut.

```console
Tappez Entrer pour voir le compteur:
compteur: 3
Tappez Entrer pour voir le compteur:
compteur: 4
Tappez Entrer pour voir le compteur:
compteur: 7
```

{{< box >}}
## Bonus

Vu qu'on a la propriete partager de la variable, on peut aussi la modifier dans le main thread. Ajoutons une option pour faire avancer le compteur manuellement.

```rs
  loop {
        input.clear();

        println!("Tappez un chiffre pour augmenter le compteur: ");
        stdout().flush().unwrap();

        stdin().read_line(&mut input).unwrap();

        let mut guard = counter.lock().unwrap();
        if let Ok(num) = input.trim().parse::<u32>() {
            *guard += num;
        };

        println!("compteur: {}", guard);
    }
```

```console
compteur: 2
Tappez un chiffre pour augmenter le compteur: 3
compteur: 6
Tappez un chiffre pour augmenter le compteur: 4
compteur: 11
```
{{< /box >}}

[code complet de l'atelier 1](https://github.com/SimonDaign0/TechnoEmergenteRustThreading/blob/main/ateliers/atelier1/src/main.rs)

### [Chapitre 2. Les atomics](./chap2)
