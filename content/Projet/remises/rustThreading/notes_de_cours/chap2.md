+++
title = "Chapitre 2"
weight = 3
+++

## Chapitre 1. L'atomicite et les mutex

Peut importe la methode que vous utilisez pour guarantir `l'access exclusif` d'une donnee par un thread, quelque part, elle utilise une variable `atomique`. Une variable est `atomique` lorsquelle guarantie une operation indivisible, ce qui veut dire qu'elle s'execute au complet d'un seul coup ou pas du tout sans exposer les etats entre. L'architechture du CPU determine quel atomiques sont disponibles et le Systeme d'exploitation les expose. En Rust, il en existe plusieurs type et on chacuns leurs propre fonctions atomiques que nous allons voir plus en detail dans les ateliers.

```rs
impl AtomicBool {
    pub fn load(&self, order: Ordering) -> bool {}
    pub fn store(&self, val: bool, order: Ordering) {}
}
```

Dans ce projet, nous allons utiliser `Ordering::Relaxed`, mais allons voir les autres types d'ordre plus tard.

// =============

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
