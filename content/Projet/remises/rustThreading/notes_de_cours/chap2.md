+++
title = "Chapitre 2. Les atomics"
weight = 3
+++

## Atomics

Pour comprendre pourquoi les variables normales causent de la corruption mémoire et pas les Mutex, il faut tout d'abord comprendre les atomics.
La majorité des méthodes utilisées pour garantir l'écriture exclusive d'une donnée par un thread, quelque part, utilise une variable atomique. Une variable est atomique lorsqu'elle garantit une opération indivisible, ce qui veut dire qu'elle s'exécute au complet d'un seul coup ou pas du tout sans exposer les états intermédiaires. L'architecture du CPU détermine quels atomiques sont disponibles et le système d'exploitation les expose. En Rust, il en existe plusieurs types disponibles avec `std::sync::atomic` et ils ont chacun leurs propres fonctions atomiques que nous allons voir plus en détail dans les ateliers.

Les fonctions les plus basiques sont store et load.

```rs
impl AtomicI32 {
    pub fn load(&self, ordering: Ordering) -> i32;
    pub fn store(&self, value: i32, ordering: Ordering);
}
```

La fonction load charge atomiquement la valeur et la retourne, alors que store enregistre atomiquement une nouvelle valeur. En voici un exemple d'utilisation :

```rs
use std::sync::atomic::AtomicI32;
use std::sync::atomic::Ordering::Relaxed;

fn main() {
    let num = AtomicI32::new(0);

    let val = num.load(Relaxed);
    num.store(val + 1, Relaxed);

    println!("nouvelle valeur: {}", num.load(Relaxed));
}
```

```console
nouvelle valeur: 1
```

Vous allez remarquer que chaque opération atomique prend en paramètre un `std::sync::atomic::Ordering`. Pour l'instant, nous allons utiliser `Ordering::Relaxed`, mais je vais expliquer brièvement ce que les autres font un peu plus tard.

Bien que notre programme fonctionne, il est inefficace de faire 2 opérations atomiques simplement pour changer une valeur. C'est pour ce cas que nous avons le choix de plusieurs autres fonctions pour des cas plus spécifiques, en voici quelques-unes du AtomicI32.

```rs
impl AtomicI32 {
    pub fn fetch_add(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_sub(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_max(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_min(&self, v: i32, ordering: Ordering) -> i32;
    pub fn swap(&self, v: i32, ordering: Ordering) -> i32;
    ...
}
```

La fonction équivalente de notre code précédent est fetch_add.

```rs
    let num = AtomicI32::new(0);

    let _old_value = num.fetch_add(1, Relaxed);

    assert_eq!(_old_value, 0);
    assert_eq!(num.load(Relaxed), 1);
```

Sachez que les entiers atomiques vont subir un comportement d'emballage (_integer overflow_) s'ils dépassent leur valeur maximale.

```rs
    let num = AtomicU32::new(u32::MAX);
    num.fetch_add(1, Relaxed);

    println!("nouvelle valeur: {}", num.load(Relaxed));
```

```console
nouvelle valeur: 0
```

Pour des cas plus complexes, il y a aussi des fonctions avec des opérations plus avancées comme compare_exchange.

```rs
impl AtomicI32 {
    pub fn compare_exchange(
        &self,
        expected: i32,
        new: i32,
        success_order: Ordering,
        failure_order: Ordering
    ) -> Result<i32, i32>;
}
```

Cette fonction a 4 paramètres dont 2 Ordering que nous pouvons ignorer pour l'instant. L'argument expected est la valeur qu'on s'attend à trouver lors de la lecture de l'atomique.
Si cette valeur est celle attendu, l'argument new remplace l'ancienne valeur et retourne la valeur lue enrobée d'un Ok(). Si la valeur dans expected est différente de celle qui a été lue, l'opération avorte et retourne la valeur lue dans un Err(). Voici un exemple emprunté de la [std](https://doc.rust-lang.org/core/sync/atomic/type.AtomicU64.html#method.compare_exchange).

```rs
    use std::sync::atomic::Ordering::{Acquire, Relaxed, SeqCst};

    let some_var = AtomicU32::new(5);

    // la valeur était bien 5 comme prévu, donc some_var est maintenant 10
    assert_eq!(some_var.compare_exchange(5, 10, Acquire, Relaxed), Ok(5));

    assert_eq!(some_var.load(Relaxed), 10);

    // la valeur n'était pas 5, donc l'opération est annulée
    assert_eq!(some_var.compare_exchange(6, 12, SeqCst, Acquire), Err(10));

    assert_eq!(some_var.load(Relaxed), 10);
```

Plusieurs Ordering différents sont utilisés comme exemple, mais le résultat est le même dans cet exemple s'ils sont tous Relaxed.
Avant de passer à l'atelier, nous allons voir ce fameux Ordering.

## Optimisations de compilateur

Dans des langages compilés comme C, C++ et Rust, le compilateur peut choisir de faire des changements à notre code pour l'optimiser et améliorer les performances. Ces changements, cependant, sont seulement faits quand ça garantit que le comportement du programme ne change pas. Voici un exemple très simple utilisant le site [Compiler explorer](https://godbolt.org/) avec le compilateur rustc 1.100.0.

```rs
#[unsafe(no_mangle)]
fn f() -> u8 {
    let mut num = 0;
    for _ in 0..10 {
        num += 10;
    }
    num
}
```

Si on compile ce programme avec une quelconque optimisation comme `-C opt-level=1`, le code assembleur retourné est :

```asm
f:
    mov     al, 100
    ret
```

Dans cet exemple, on peut voir que le compilateur a remarqué que la valeur de num n'est pas utilisée entre sa création et son retour de la fonction, donc il ignore complètement la boucle et retourne directement la valeur 100. Cette correction est bien appréciée puisque ça nous permet de nous concentrer sur la lisibilité de notre code plutôt que d'essayer de faire des optimisations obfusquantes. Ce phénomène est une des raisons pour lesquelles on peut avoir besoin de _memory ordering_.

> [!INFO]
> Cette section condense l'explication du _memory ordering_ pour le contexte de l'atelier 2. Pour une explication beaucoup plus complète et détaillée du sujet, je vous invite à aller en voir la source : [Memory Ordering](https://mara.nl/atomics/memory-ordering.html).

### Memory Ordering

Rappelez-vous que j'ai dit que le compilateur fait des optimisations qui s'assurent de ne pas changer le comportement de notre programme ? Eh bien, ça ne s'applique pas dans la relation entre plusieurs threads. Utilisons l'exemple dans [Reordering and Optimizations](https://mara.nl/atomics/memory-ordering.html) :

```rs
fn f(a: &mut i32, b: &mut i32) {
    *a += 1;
    *b += 1;
    *a += 1;
}
```

Si on utilise Compiler Explorer une fois de plus avec `-C opt-level=3` :

```asm
f:
        inc     dword ptr [rsi]     ; incremente le premier argument (b)
        mov     eax, dword ptr [rdi]
        add     eax, 2              ; ajoute 2 au deuxieme argument (a)
        mov     dword ptr [rdi], eax
        ret
```

Comme mentionné dans le livre, le compilateur va probablement réaliser que l'ordre de nos opérations n'a aucune importance, ce qui lui permet de les condenser et de changer l'ordre d'exécution. Voici l'équivalent en Rust :

```rs
fn f(a: &mut i32, b: &mut i32) {
    *b += 1;
    *a += 2;
}
```

Ensuite, un processeur pourrait, par exemple, avoir b de disponible dans la cache alors qu'il va chercher a. Dans ce cas, l'incrémentation de b se ferait avant celle de a. Dans cet exemple, ça ne change rien, mais voyons un cas dans lequel ce serait important.

```rs
    static mut DATA: u32 = 0;
    static READY: AtomicBool = AtomicBool::new(false);
```

Ici, on peut imaginer que DATA est une valeur importante qui peut nous être retournée d'un thread, par contre elle n'est pas encore prête. Pour signaler aux autres threads quand elle le sera, on utilise un booléen atomique qui sera changé à true juste après l'écriture de DATA. Par contre, souvenez-vous, rien ne garantit que le compilateur ou le CPU suive l'ordre de ces instructions. Dans un cas improbable, mais possible, il se pourrait que READY soit changé à true juste avant que DATA soit écrite et que, dans ce court laps de temps, un autre thread voie que DATA est disponible et la lise. C'est pour cette raison que le _memory ordering_ existe. Voici les 3 ordres les plus communs .

### Ordering::Relaxed

L'ordre Relaxed est le plus simple considérant qu'il ne garantit aucun ordre d'exécution.

### Ordering::{Release, Acquire}

Ces ordres vont ensemble et sont les principaux qui disent au compilateur quel ordre doit être suivi. Quand une opération store utilise Release, tout ce qu'il se passe avant dans le scope est garanti d'être arrivé avant qu'une opération load qui utilise Acquire arrive. Voici un exemple où cet ordre peut avoir un impact :

```rs
use std::sync::atomic::AtomicBool;
use std::sync::atomic::Ordering::{Acquire, Release};
use std::thread;
use std::time::Duration;

fn main() {
    static mut VALUE: u32 = 0;
    static READY: AtomicBool = AtomicBool::new(false);

    thread::spawn(move || {
        println!("Waiting...");
        thread::sleep(Duration::from_secs(5));

        // (Normalement en Rust, utiliser static mut de cette façon n'est pas sécuritaire.
        // Ici, on l'utilise de cette façon pour démontrer l'effet du Ordering)
        unsafe { VALUE = 5 }
        READY.store(true, Release);
    });

    while !READY.load(Acquire) {}

    println!("{}", unsafe { VALUE });
}
```

Dans ce code, le thread principal attend que READY soit changé à true, ce qui représente le fait que VALUE a été écrite. On utilise READY.store(true, **Release**) pour s'assurer que unsafe { VALUE = 5 } arrive avant l'opération store et on utilise !READY.load(**Acquire**) pour respecter cet ordre.

Bien que l'implémentation soit assez différente, c'est ce genre de concept que les Mutex utilisent pour s'assurer que le unlock arrive avant un autre lock.

Il existe plusieurs autres ordres, mais c'est ici que se termine l'étendue du _memory ordering_ pour ce projet.

### [Atelier 2. Manipulations d'atomics](../ateliers/at2)

### [Chapitre 3. POSIX et Futex](./chap3)
