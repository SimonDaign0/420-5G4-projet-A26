+++
title = "Atelier 1. Gestionnaire d'événements"
weight = 1
+++

## Gestionnaire d'événements

Dans ce court atelier, nous allons utiliser 2 threads séparés pour gérer un événement utilisateur (entrée dans la console) en même temps que d'incrémenter un compteur sans blocage.

Commençons par demander à l'utilisateur d'entrer une touche avec `std::io::stdin` pour voir le compteur.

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

Notre programme attend l'entrée utilisateur, la copie dans notre input String et puis imprime le compteur à l'écran. Par contre, le compteur n'augmente pas, ajoutons +1 à chaque seconde. Aussi, considérant que `stdin().read_line()` performe un append sur notre input String, on doit le clear à chaque itération pour conserver seulement la dernière entrée utilisateur et ne pas faire grandir notre String indéfiniment.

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

Notre compteur devrait maintenant s'afficher chaque seconde, mais nous avons un problème : `stdin().read_line()` bloque le thread courant pour attendre l'entrée utilisateur et ne met pas à jour le compteur. Pour régler ce problème, nous pouvons bouger le compteur sur son propre thread.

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

Tout semble en ordre et pourtant, quand on exécute le code, notre entrée n'est pas prise en considération. Regardons un peu ce que nous faisons avec notre nouveau thread.

```rs
thread::spawn(move || {
        loop {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
            sleep(Duration::from_secs(1));
        }
    });

```

1. On rentre dans la boucle et prenons la garde, ce qui lock() le mutex.
2. On incrémente la valeur par 1.
3. On bloque le thread pendant 1 seconde et puis on recommence.

L'erreur est que pendant la seconde qu'on bloque le thread, on ne drop pas la garde donc notre autre thread ne peut pas y accéder. Une bonne habitude en utilisant des mutex pour éviter ce genre de situation est de drop la garde aussitôt qu'on ne l'utilise plus. Dans ce cas-ci, nous avons 3 manières de régler le problème.

### Bouger le sleep

En mettant le sleep avant la garde, elle est créée, incrémente le compteur et est droppée immédiatement, libérant la garde.

```rs
    loop {
            sleep(Duration::from_secs(1));
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
        }
```

### Réduire le scope

En plaçant `{}` autour de la partie utilisant notre garde, cela la fait drop aussitôt que ce inner scope finit, soit juste avant le sleep.

```rs
    loop {
        {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
        }
            sleep(Duration::from_secs(1));
        }
```

### Drop manuellement

Quand la valeur quitte le scope, elle appelle implicitement la fonction `fn drop(T)`. Cette fonction peut aussi être appelée manuellement pour drop la valeur avant la fin de son scope.

```rs
  loop {
            let mut guard = counter_cl.lock().unwrap();
            *guard += 1;
            drop(guard);

            sleep(Duration::from_secs(1));
        }
```

Si on exécute le code à nouveau, on peut voir que la valeur s'incrémente comme il le faut.

```
Tappez Entrer pour voir le compteur:
compteur: 3
Tappez Entrer pour voir le compteur:
compteur: 4
Tappez Entrer pour voir le compteur:
compteur: 7
```

{{< box >}}
## Bonus

Vu qu'on a la propriété partagée de la variable, on peut aussi la modifier dans le thread principal. Ajoutons une option pour faire avancer le compteur manuellement.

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

### [code complet de l'atelier 1](https://github.com/SimonDaign0/TechnoEmergenteRustThreading/blob/main/ateliers/atelier1/src/main.rs)

### [Chapitre 2. Les atomics](../notes_de_cours/chap2)
