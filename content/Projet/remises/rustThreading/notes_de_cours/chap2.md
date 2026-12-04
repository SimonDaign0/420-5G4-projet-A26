+++
title = "Chapitre 2. L'atomicite"
weight = 3
+++

## Les atomics

Pour comprendre pourquoi les variables normales causent de la corruption memoire et pas les Mutex, Il faut tout dabord comprendre les atomics.
Peut importe la methode que vous utilisez pour guarantir `l'access exclusif` d'une donnee par un thread, quelque part, elle utilise une variable `atomique`. Une variable est `atomique` lorsquelle guarantie une operation indivisible, ce qui veut dire qu'elle s'execute au complet d'un seul coup ou pas du tout sans exposer les etats entre. L'architechture du CPU determine quel atomiques sont disponibles et le Systeme d'exploitation les expose. En Rust, il en existe plusieurs type disponible avec `std::sync::atomics` et on chacuns leurs propre fonctions atomiques que nous allons voir plus en detail dans les ateliers.

Les fonctions les plus basiques sont `store` et `load`.

```rs
impl AtomicI32 {
    pub fn load(&self, ordering: Ordering) -> i32;
    pub fn store(&self, value: i32, ordering: Ordering);
}
```

La fonction load charge atomiquement la valeur et la retourne alors que store enregistre atomiquement une nouvelle valeur. En voici un exemple d'utilisation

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

Vous allez remarquer que chaque operation atomique prend en parammetre un `std::sync::atomic::Ordering`. Pour ce projet, nous allons exclusivement utiliser `Ordering::Relaxed`, mais je vais tout de meme expliquer bievement ce que les autres fond un peut plus tard.

Bien que notre programme fonctione, il est innefficace de faire 2 operations atomiques simplement pour changer une valeur. C'est pour ce cas que nous avons le choix de plusieurs autres fonctions pour des cas plus specificques, en voici quelque unes du `AtomicI32`.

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

La fonction equivalente de notre code precedent est fetch_add.

```rs
    let num = AtomicI32::new(0);

    let _old_value = num.fetch_add(1, Relaxed);

    assert_eq!(_old_value, 0);
    assert_eq!(num.load(Relaxed), 1);
```

Sachez que les entiers atomiques vont exepriencer un compotement d'embalage (Integer overflow) sils depassent leurs valeur maximum.

```rs
    let num = AtomicU32::new(u32::MAX);
    num.fetch_add(1, Relaxed);

    println!("nouvelle valeur: {}", num.load(Relaxed));
```

```console
nouvelle valeur: 0
```

Pour des cas plus complexes, il y a aussi des fonctions avec des operations plus avancees comme compare_exchange.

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

Cette fonction a 4 parametres dont 2 Ordering que nous pouvons ignorer pour l'instant. L'argument expected est la valeur qu'on s'attend de trouver lors de la lecture de l'atomique.
Si cette valeur est la meme, l'arguement new remplace l'encienne valeur et retourne la valeur lu enrobee d'un Ok(). Si la valeur dans expected est differente ce celle qui a ete lu, l'operation aborde et retourne la valeur lu dans un Err(). Voici un exemple emprunte de la [std](https://doc.rust-lang.org/core/sync/atomic/type.AtomicU64.html#method.compare_exchange).

```rs
    use std::sync::atomic::Ordering::{Acquire, Relaxed, SeqCst};

    let some_var = AtomicU32::new(5);

    // la valeur etais bien 5 comme prevu, donc some_var est maintenant 10
    assert_eq!(some_var.compare_exchange(5, 10, Acquire, Relaxed), Ok(5));

    assert_eq!(some_var.load(Relaxed), 10);

    // la valeur n'etais pas 5, donc l'operation est cancelee
    assert_eq!(some_var.compare_exchange(6, 12, SeqCst, Acquire), Err(10));

    assert_eq!(some_var.load(Relaxed), 10);
```

Plusieurs Ordering different sont utilisee comme exemple, mais le resultat est le meme dans cet exemple si ils sont tous Relaxed.
Avant de passer a l'atelier, nous allons ce fameu Ordering.

## Compiler optimisations

Dans des langages compilee comme C, C++ et Rust, le compilation peut choisir de faire des changements a notre code pour l'optimiser et ameliorer les performances. Ces changements, cependant, sont seulement fait quand ca guaranti que le comprtement du programme ne change pas. Voici un exemple tres simple utilisant le site [Compiler explorer](https://godbolt.org/) avec le compilateur rustc 1.100.0.

`Code de base`

```rs
#[unsafe(no_mangle)]
fn f() -> u8{
    let mut num = 0;
    for _ in 0..10 {
        num += 10;
    }
    num
}
```

Si on compile ce programme avec quelconque optimisation comme `-C opt-level=1`, Le code assembleur retournee est.

```asm
f:
    mov     al, 100
    ret
```

Dans cet exemple, on peut voir que le compilateur a remarquee que la valeur de num n'est pas utilisee entre sa creation et son retour de la fonction, donc, il ignore completement la boucle et retourne directement la valeur 100. Cette correction est bien aprecier puisque ca nous permet de se concentrer sur la lisibilite de notre code plutot que d'essayer de faire des optimisation obfusquante. Ce phenomene est une des raisons pour lesquelles on peut avoir besoin de memory ordering.

> [!INFO]
> Cette section est condenser l'explication du memory ordering et pour le contexte de l'atelier 2. Pour une explication beaucoup plus complete est detaillee du sujet, je vous invite a en aller voir la source [Memory Ordering](https://mara.nl/atomics/memory-ordering.html). Si cela ne vous interesse pas, vous pouvez aussi passer directement a l'[Atelier 2.](../ateliers/at2)

### Memory Ordering

Rapellez vous que j'ai dit que le compilateur fait des optimisations qui s'assure de ne pas changer comportement de notre programme? Et bien ca ne s'applique dans la relations entre plusieurs threads. Utilison l'exemple dans [Reordering and Optimizations](https://mara.nl/atomics/memory-ordering.html)

```rs
fn f(a: &mut i32, b: &mut i32) {
    *a += 1;
    *b += 1;
    *a += 1;
}
```

Si on utilise compiler explorer une fois de plus avec -C opt-level=3

```asm
f:
        inc     dword ptr [rsi]     ; incremente le premier argument (b)
        mov     eax, dword ptr [rdi]
        add     eax, 2              ; ajoute 2 au deuxieme argument (b)
        mov     dword ptr [rdi], eax
        ret
```

Comme mentionee dans le livre, le compilateur va probablement realiser que l'ordre de nos operations n'a aucune importance ce qui lui permet de les condencer et change l'ordre d'execution. Voici l'equivalent un rust

```rs
fn f(a: &mut i32, b: &mut i32) {
    *b += 1;
    *a += 2;
}
```

Ensuite, un processeur pourrais, par exemple, avoir `*b` de disponible dans la cache alors qu'il aie chercher `*a`. Dans ce cas, l'incrementation de `*b` se feraient avant celle de `*a`. Dans cet exemple, ca ne change rien, mais voyons un cas dans lequel ce serais important.

```rs
    static mut DATA: u32 = 0;
    static READY: AtomicBool = AtomicBool::new(false);
```

Ici, on peut imaginer que data est une valeur importance qui peut nous etre retourner d'un thread, par contre elle n'est pas encore prete. Pour signaler au autres threads quand elle le sera, on utilise un boolean atomique qui sera change a true juste apres l'ecriture de DATA. Par contre, souvenez vous, rien ne guaranti que le compilateur ou le Cpu suive l'ordre de ces instructions. Dans un cas improbable, mais possible, il se pourrait que READY soient changee a true juste avant que DATA soit ecrite et que dans ce cour lapse de temps, un autre thread voie que DATA est disponible et la lise. C'est pour cette raison que le memory ordering existe. En voici 3.

### Ordering::Relaxed

L'order relaxed est la plus simple considerent qu'elle ne guaranti aucune ordre d'execution.

### Ordering::{Release, Aquire}

Ces ordres vont ensemble et sont les principales qui disent au compilateur quel ordre doit etre suivit. Quand une operation store utilise Release, tout ce qu'il se passe avant dans le scope est mis est guaranti d'etre arrive avant qu'une operation load qui utilise Acquire arrive. Voici un exemple ou cette ordre peut avoir un impact.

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

        // (Normalement en Rust, utiliser static mut de cette facon n'est pas securitaire.
        // Ici, on l'utilise de cette facon pour demontrer l'effet du Ordering)
        unsafe { VALUE = 5 }
        READY.store(true, Release);
    });

    while !READY.load(Acquire) {}

    println!("{}", unsafe { VALUE });
}
```

Dans ce code, le thread principale attend que READY soit change a true ce qui represente le fiat que VALUE a ete ecrite. On utilise `READY.store(true, Release)` pour assurer `unsafe { VALUE = 5 }` arrive avant l'operation store et on utilise `!READY.load(Acquire)` pour respecter cet ordre.

Bien que l'implementation soit assez differente. C'est ce genre de concept que les Mutex utilisent pour s'assurer que le unlock arrive avant un autre lock.

Il existe plusieurs autre Ordres, mais c'est ici que se termine l'etendu du memory ordering pour ce projet. Nous n'allons utiliser que `Ordering::Relaxed` pour le projet, mais il peut etre bien interessant de connaitre le concept. Pour une expliquation plus detailee et bien plus en etendu sur le sujet, je vous invite encore une fois a aller voir [Memory Ordering](https://mara.nl/atomics/memory-ordering.html).

### [Atelier 2.](../ateliers/at2)

### [Chapitre 3. POSIX et Futex](./chap3)
