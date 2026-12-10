+++
title = "Atelier 3. Futex"
weight = 3
+++

## Endormir un thread

En utilisant Futex, commençons par essayer simplement d'endormir un thread.

Si ce n'est pas déjà fait, ajoutez la crate `libc` avec `cargo add libc`.
Nous allons aussi faire en sorte que notre programme ne compile pas si la plateforme de compilation n'est pas Linux, puisque ces syscalls sont spécifiques à la plateforme.

Insérez ces lignes en haut de votre fichier `main.rs`.

```rs
#[cfg(not(target_os = "linux"))]
compile_error!("Plateforme linux supporté seulement!");
```

D'accord, donc pour commencer, lisons la signature du syscall en ouvrant `man futex` dans un terminal.

En regardant le synopsis, on peut voir que tous les appels futex partagent les mêmes 3 premiers arguments.

```console
long syscall(SYS_futex, uint32_t *uaddr, int op, ...);
```

Ces arguments sont :

1. Le numéro du syscall futex (202 sur `x86_64`)

2. L'adresse d'un `AtomicU32`

3. L'opération futex qu'on veut utiliser

Petit rappel des types d'appels futex :

```console
    FUTEX_WAIT(2const)
    FUTEX_WAKE(2const)
    FUTEX_FD(2const)
    FUTEX_REQUEUE(2const)
    FUTEX_CMP_REQUEUE(2const)
    FUTEX_WAKE_OP(2const)
    FUTEX_WAIT_BITSET(2const)
    FUTEX_WAKE_BITSET(2const)
```

Commençons par remplir les arguments de base en Rust dans notre fonction.

```rs
use std::sync::atomic::AtomicU32;

pub fn wait(a: &AtomicU32) {
    unsafe {
        libc::syscall(
            libc::SYS_futex,                    // Le futex syscall.
            a as *const AtomicU32,              // L'atomic utilisee.
            libc::FUTEX_WAIT,                   // L'operation wait (sleep).
            ...                                 // prochains arguments
        );
    }
}
```

Ensuite, regardons les arguments spécifiquement pour `futex_wait` :

```console
FUTEX_WAIT(2const)
```

Les autres arguments varient selon le type de Futex, mais dans ce cas, il prend 2 arguments supplémentaires.

4. Un entier qui détermine si le thread est éligible pour se réveiller en comparant à la variable atomique passée dans le 2e paramètre du syscall.
   Par exemple, si ce 4e paramètre est égal à `0` et que l'atomique est aussi égal à `0` et que ce thread reçoit une requête de wake, il va l'ignorer. Par contre, si elle est différente, il va se réveiller. Nous allons bientôt voir un exemple.

5. Un pointeur vers un temps spécifique qui signifie le _timeout_ qui peut réveiller le thread s'il n'a pas été réveillé par une autre source. Si ce pointeur est null, le thread n'a pas de _timeout_.

Voici l'implémentation équivalente de `sleep`.

```rs
pub fn wait(a: &AtomicU32, expected: u32 ,timeout: Duration) {
    let ts = libc::timespec {
        tv_sec: timeout.as_secs() as libc::time_t,
        tv_nsec: timeout.subsec_nanos() as libc::c_long,
    };

    unsafe {
        libc::syscall(
            libc::SYS_futex,              // Le futex syscall.
            a as *const AtomicU32,        // L'atomic utilisee.
            libc::FUTEX_WAIT,             // L'operation wait (sleep).
            expected,                     // La valeur attendu.
            &ts as *const libc::timespec, // timeout.
        );
    }
}
```

Essayons de l'utiliser dans notre programme.

```rs
fn main() {
    let a = AtomicU32::new(0);
    let expected = 0;

    wait(&a, expected, Duration::from_secs(5));

    println!("5 secondes écoulée");
}
```

Nous avons maintenant une version équivalente à `std::thread::sleep`. Pour la rendre identique, on peut copier notre `wait` et enlever les arguments dont on n'a pas besoin pour les _hardcoder_ dans le syscall.

```rs
fn main() {
    //thread::sleep(Duration::from_secs(5));
    sleep(Duration::from_secs(5));
    println!("5 secondes écoulées");
}

pub fn sleep(dur: Duration) {
    let ts = libc::timespec {
        tv_sec: dur.as_secs() as libc::time_t,
        tv_nsec: dur.subsec_nanos() as libc::c_long,
    };

    unsafe {
        libc::syscall(
            libc::SYS_futex,
            &0u32 as *const u32,
            libc::FUTEX_WAIT,
            0,
            &ts as *const libc::timespec,
        );
    }
}
```

L'équivalent directement en C est comme suit.

```C
#include <linux/futex.h> // FUTEX_WAIT
#include <stdint.h>      // uint32_t
#include <stdio.h>
#include <sys/syscall.h> // SYS_futex
#include <time.h>        // struct timespec
#include <unistd.h>      // syscall()

typedef uint32_t u32;

void futex_sleep(uint32_t dur) {
  const struct timespec ts = {.tv_sec = dur, .tv_nsec = dur * 1000000000};
  syscall(SYS_futex, &(u32){0}, FUTEX_WAIT, 0, &ts);
};

int main() {
  futex_sleep(5);
  printf("5 secondes écoulées\n");

  return 0;
}
```

L'implémentation de notre `sleep` est bien, mais elle nous limite à un temps spécifique alors que nous avons vu qu'on a l'option de ne pas en ajouter.
Revenons maintenant à notre fonction `wait` et enlevons le _timeout_.

```rs
pub fn wait(a: &AtomicU32, expected: u32) {
    unsafe {
        libc::syscall(
            libc::SYS_futex,
            a as *const AtomicU32,
            libc::FUTEX_WAIT,
            expected,
            std::ptr::null::<libc::timespec>(),
        );
    }
}
```

Maintenant, notre fonction dépend qu'un autre thread la réveille pour continuer. Pour cela, nous allons utiliser :

```console
FUTEX_WAKE(2const)
```

```rs
pub fn wake(a: &AtomicU32, th_count: u32) {
    unsafe {
        libc::syscall(
            libc::SYS_futex,
            a as *const AtomicU32,
            libc::FUTEX_WAKE,
            th_count, // Le nombre de thread a réveiller
        );
    }
}

```

On peut maintenant utiliser les 2 fonctions en paire.

```rs
use std::io::{Write, stdin, stdout};
use std::sync::atomic::Ordering::{Acquire, Release};
use std::sync::Arc;

fn main() {
    let a = Arc::new(AtomicU32::new(0));
    let a_cl = Arc::clone(&a);

    thread::spawn(move || {
        let mut input = String::new();

        stdin().read_line(&mut input).unwrap();

        a_cl.store(1, Release);
        wake(&a_cl, 1)
    });

    println!("thread principal endormi");

    while a.load(Acquire) == 0 {
        wait(&a, 0);
    }
    println!("thread principale réveillé!");
}
```

Dans ce code, le thread principal en _spawne_ un nouveau puis s'endort. Ensuite, le _spawned thread_ attend une entrée utilisateur pour changer la valeur de l'atomique afin qu'elle ne soit plus égale à la condition du wait, puis réveille le _main thread_. Notez que le wait du thread principal est dans une boucle ; au cas où il se réveillerait sans qu'on ne le veuille, la condition de la boucle while le remet directement en sommeil.

Comme dernier exercice, nous allons utiliser FUTEX_WAIT_BITSET(2const) et FUTEX_WAKE_BITSET(2const).
Ces derniers sont identiques à FUTEX_WAIT(2const) et FUTEX_WAKE(2const), mais ajoutent un _flag_ qui permet de seulement réveiller certains threads qui le supportent. Pour se faire réveiller, ces threads doivent partager au moins 1 bit du _flag_ utilisé dans le wake. Voici l'implémentation.

```rs
pub fn wait_bitset(a: &AtomicU32, expected: u32, mask: u32) {
    unsafe {
        libc::syscall(
            libc::SYS_futex,
            a as *const AtomicU32,
            libc::FUTEX_WAIT_BITSET,
            expected,
            std::ptr::null::<libc::timespec>(), //timeout
            std::ptr::null::<libc::timespec>(), //ignoree
            mask, //le mask de bits utiliser pour reveiller etre reveillee
        );
    }
}

pub fn wake_bitset(a: &AtomicU32, th_count: u32, mask: u32) {
    unsafe {
        libc::syscall(
            libc::SYS_futex,
            a as *const AtomicU32,
            libc::FUTEX_WAKE_BITSET,
            th_count,                           // Le nombre de thread a reveiller
            std::ptr::null::<libc::timespec>(), //ignoree
            std::ptr::null::<libc::timespec>(), //ignoree
            mask, //le mask de bits utiliser pour reveiller le wait_bitset
        );
    }
}

```

Rappelez-vous que pour que wake_bitset réveille wait_bitset, ils doivent partager un bit. Un wake_bitset(..., 0b110010**1**0) va réveiller un wait_bitset(..., 0b001100**1**0), mais pas un wait_bitset(..., 0b00110101).

Pour voir cette distinction, nous allons créer 2 threads avec les _bitsets_ `1` (0b00000001) et `2` (0b00000010) et les réveiller un après l'autre.

```rs
fn main() {
    let a = Arc::new(AtomicU32::new(0));
    let threads_awake = Arc::new(AtomicU32::new(0));

    for n in 1..=2 { //n = 0b00000001 et 0b00000010
        let a = Arc::clone(&a);
        let awake_threads = Arc::clone(&threads_awake);

        thread::spawn(move || {
            while a.load(Acquire) == 0 {
                wait_bitset(&a, 0, n);
            }
            println!("Thread {} réveillé", n);
            awake_threads.fetch_add(1, Release);
        });
    }

    let mut input = String::new();
    while threads_awake.load(Acquire) < 2 {
        input.clear();
        println!("Numero du thread a réveiller: ");
        stdin().read_line(&mut input).unwrap();

        if let Ok(num) = input.trim().parse::<u32>() {
            a.store(1, Release);
            wake_bitset(&a, 1, num);
            sleep(Duration::from_millis(10)); // laisser le temps au fetch_add d'arriver
        }
    }

    println!("tout les threads sont éveillée");
}
```

On peut maintenant réveiller les threads qu'on veut sur demande.

```console
Numero du thread a réveiller:
1
Thread 1 réveillé
Numero du thread a réveiller:
2
Thread 2 reveillee
tous les threads sont éveilée
```

On peut bien évidemment les réveiller dans l'ordre inverse :

```console
Numero du thread a réveiller:
2
Thread 2 réveillé
Numero du thread a réveiller:
1
Thread 1 réveillée
tous les threads sont éveilée
```

{{< box >}}

## Bonus

Vu que le _flag bitset_ peut contenir plusieurs bits à 1, on peut aussi réveiller les 2 threads en même temps !
En utilisant `3` comme _flag_, on obtient 0b00000011, ce qui correspond aux _flags_ 1 et 2.

Ne pas oublier d'augmenter le nombre de threads à réveiller à 2 :

```rs
wake_bitset(&a, 2, num);
```

```console
Numero du thread a réveiller:
3
Thread 1 réveillé
Thread 2 réveillé
tout les threads sont éveillée
```

{{< /box >}}

[code complet de l'atelier 3](https://github.com/SimonDaign0/TechnoEmergenteRustThreading/blob/main/ateliers/atelier3/src/main.rs)
