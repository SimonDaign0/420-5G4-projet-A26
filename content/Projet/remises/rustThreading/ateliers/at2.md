+++
title = "Atelier 2. Manipulations d'atomics"
weight = 2
+++

## Manipulations d'atomics

reprenon l'exercice de l'atelier 1 pour implementer notre propre mutex, sans le fait d'endormir les threads dans la file d'attente. On appele cette implementation un spinlock puisque les threads boucles et regarde chaque iteration sil peuvent avoir access.

Connaisant les atomics, on peut maintenant tout aussi bien juger qu'un Mutex n'est pas necessaire dans ce cas. Le resultat reste le meme, sans lock les threads. Remplacon le.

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

Maintenant qu'on utilise un atomic, essayon d'utiliser quelques fonctions implementees dans un `AtomicU32`.
Suposon qu'on veut lancer plusieurs taches en meme temps et enregistrer quel thread fini sa tache en premier.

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

Ici, chaque thread recoi un identifiant 1-3 et est donne une tache qui prend le meme nombre de temps en secondes que son identifiant. On attend ensuite 4 secondes dans le thread principale et puis regardons quel thread a fini en premier. La reponse devrai etre evidament 1, par contre si on roule le programme, on a une repons differente.

```console
Tache gagnante: 3
```

Vous avez surement deviner que c'est parceque chaque tread ecrase le resultat de l'ancien apres avoir terminee, ce que nus voulons, c'est seulement modifier la valeur si elle est a 0. Pour ce faire, nous pouvons utiliser compare_exchange.

```rs
fn some_work(task_id: u32, report_win: Arc<AtomicU32>, duration: Duration) {
    thread::sleep(duration);
    let _ = report_win.compare_exchange(0, task_id, Relaxed, Relaxed);
}
```

Avec cette implementation, on verifie que la valeur est 0. Si elle l'est, on asigne note id, si elle ne l'est pas, on ne fait rien.
Maintenant si on execute le programme, on devrai observer la bonne gagnate

```console
Tache gagnante: 1
```
