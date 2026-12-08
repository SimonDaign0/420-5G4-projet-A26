+++
title = "Atelier 2. Manipulations d'atomics"
weight = 2
+++

## Manipulations d'atomics

Reprenons l'exercice de l'atelier 1. Connaissant les atomics, on peut maintenant juger qu'un Mutex n'est pas nécessaire dans ce cas. Le résultat reste le même, sans lock les threads. Remplaçons-le.

```rs
    use std::sync::atomic::{AtomicU32, Ordering::Relaxed};

    let counter = Arc::new(AtomicU32::new(0));

    let counter_cl = Arc::clone(&counter);
    thread::spawn(move || {
        loop {
            sleep(Duration::from_secs(1));
            counter_cl.fetch_add(1, Relaxed);
        }
    });

    let mut input = String::new();
    loop {
        input.clear();

        print!("Tappez un chiffre pour augmenter le compteur: ");
        stdout().flush().unwrap();

        stdin().read_line(&mut input).unwrap();

        if let Ok(num) = input.trim().parse::<u32>() {
            counter.fetch_add(num, Relaxed);
        };

        let value = counter.load(Relaxed);
        println!("compteur: {}", value);
    }
```

Maintenant qu'on utilise un atomic, essayons d'utiliser quelques fonctions implémentées dans un `std::sync::atomic::AtomicU32`.
Supposons qu'on veut lancer plusieurs tâches en même temps et enregistrer quel thread finit sa tâche en premier.

```rs
fn main() {
    let winner = Arc::new(AtomicU32::new(0));

    for id in 1..=3 {
        let winner = Arc::clone(&winner);
        thread::spawn(move || some_work(id, winner, Duration::from_secs(id as u64)));
    }

    while winner.load(Relaxed) == 0 {
        sleep(Duration::from_secs(4));
    }

    println!("Tache gagnante: {}", winner.load(Relaxed));
}

fn some_work(task_id: u32, report_win: Arc<AtomicU32>, duration: Duration) {
    thread::sleep(duration);
    report_win.store(task_id, Relaxed);
}
```

Ici, chaque thread reçoit un identifiant de 1 à 3 et se voit attribuer une tâche qui prend le même temps en secondes que son identifiant. On attend ensuite 4 secondes dans le thread principal, puis regardons quel lequel a fini en premier. La réponse devrait être évidemment 1, par contre si on roule le programme, on a une réponse différente.

```console
Tache gagnante: 3
```

Vous avez sûrement deviné que c'est parce que chaque thread écrase le résultat de l'ancien après avoir terminé ; ce que nous voulons, c'est seulement modifier la valeur si elle est à 0. Pour ce faire, nous pouvons utiliser compare_exchange.

```rs
fn some_work(task_id: u32, report_win: Arc<AtomicU32>, duration: Duration) {
    thread::sleep(duration);
    let _ = report_win.compare_exchange(0, task_id, Relaxed, Relaxed);
}
```

Avec cette implémentation, on vérifie que la valeur est 0. Si elle l'est, on assigne notre id, si elle ne l'est pas, on ne fait rien.
Maintenant, si on exécute le programme, on devrait observer la bonne gagnante :

```console
Tache gagnante: 1
```

### [code complet de l'atelier 2](https://github.com/SimonDaign0/TechnoEmergenteRustThreading/blob/main/ateliers/atelier2/src/main.rs)

### [Chapitre 3. POSIX et Futex](../notes_de_cours/chap3)
