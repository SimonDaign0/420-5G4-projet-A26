+++
title = "Chapitre 1"
weight = 2
+++

## Chapitre 1. L'atomicite et les mutex

Peut importe la methode que vous utilisez pour guarantir `l'access exclusif` d'une donnee par un threads, quelque part, elle utilise une variable `atomique`. Une variable est `atomique` lorsquelle guarantie une operation indivisible, ce qui veut dire qu'elle s'execute au complet d'un seul coup ou pas du tout sans exposer les etats entre. L'architechture du CPU determine quel atomiques sont disponibles et le Systeme d'exploitation les expose. En `Rust`, il en existe plusieurs type, mais dans ce projet, nous allons utiliser le `AtomicU64` et le `AtomicBool` et on chacuns leurs propre fonctions atomiques que nous allons voir plus en detail dans les ateliers.

Exemple d'utilisation

```rs
use std::sync::atomic::Ordering::Relaxed;
use std::sync::atomic::{AtomicBool, AtomicU64};

fn main() {
    let num = AtomicU64::new(0);

    num.store(1, Relaxed); //store() initialise la valeur

    assert_eq!(num.load(Relaxed), 1); //load() lit la valeure atomiquement
}
```

Certains atomiques comme AtomicU64 peut implementer une fonction atomique qui

Dans ce projet, nous allons utiliser `Ordering::Relaxed`, mais allons voir les autres types plus tard.
