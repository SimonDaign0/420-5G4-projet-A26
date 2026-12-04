+++
title = "Atelier 3. Futex"
weight = 3
+++

## Endormir un thread

Utilisant Futex, commencon par essayer simplement d'endormir un thread.

Si ce n'est pas deja fait, ajouter la crate libs c avec `cargo add libc`.
Nous allons aussi faire en sorte que notre programme ne compile pas si la plateforme de compilation n'est pas linux puisque ces syscalls sont plateforme specifique.

inserer ces lignes au top de votre main.rs.

```rs
#[cfg(not(target_os = "linux"))]
compile_error!("Plateforme linux supporte seulement!");
```

Daccord, donc pour commencer, lisons la signature du syscall en ouvran `man futex` dans un terminal.

En regardant le synopsis on peut voir que tous les appel futex partagent les meme 3 premiers arguments.

```console
long syscall(SYS_futex, uint32_t *uaddr, int op, ...);
```

Ces arguments sont:

1. Le numero du futex syscall: (202 sur x86_64)
2. L'adresse d'un `AtomicU32`
3. L'operation futex qu'on veut utiliser

Petit rappel des types de futex call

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

commecons par un remplir les arguments de base en rust dans notre fonction.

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

Ensuite, regardons les argument specifiquement pour futex_wait

```console
FUTEX_WAIT(2const)
```

Les autres arguments varie selon le type de Futex, mais dans ce cas, il prend 2 arguent suplementaire.

4. Un entier qui determine si le thread est elligible pour se reveiller en comparant a la variable atomique en parametre dans le 2e parametre du syscall.
   Par exemple, si ce 4e parametre est egal a 0 et l'atomique est aussi egal a 0 et ce thread resoit une requete de wake, il va l'ignorer. Par contre, si elle est differente, il va se reveiller. Nous allons bientot voir un exemple.
5. Un pointeur vers un temps specifique qui signifie le timeout qui peut eveiller le thread si'il n'a pas ete eveille par une autre source. Si ce pointer est null, le thread n'a pas de timeout

Voici l'implementation equivalente de sleep.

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

Essayon de l'utiliser dans notre programme.

```rs
fn main() {
    let a = AtomicU32::new(0);
    let expected = 0;

    wait(&a, expected, Duration::from_secs(5));

    println!("5 secondes ecoulee");
}
```

Nous avons maintenant une version equivalent a `std::thread::sleep`. Pour la rendre identique, on peut copier notre wait et enelver les arguments qu'on n'a pas besoin pour les hard code dans le syscall.

```rs
fn main() {
    //thread::sleep(Duration::from_secs(5));
    sleep(Duration::from_secs(5));
    println!("5 secondes ecoulee");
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

L'implementation de notre sleep est bien, mais elle nous limite a un temps specifique alors que nous avons vu qu'on a l'option de ne pas en ajouter.
Revenons maintenant a notre fonction wait et enlevon le timeout.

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

Maintenant, notre fonction depend qu'un autre thread la reveille pour continuer. Pour cela, nous allons utiliser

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
            th_count, // Le nombre de thread a reveiller
        );
    }
}

```

On peut maintenant utiliser les 2 fonction en paire.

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
    println!("thread principale reveille!");
}
```

Dans ce code, le thread principale en spawn un nouveau puis s'endord. Ensuite, le spawned thread attend une entree utilisateur pour appeler changer la valeur de l'atomic pour qu'elle ne soit pas egal a la condition du wait, puis, reveille le main thread. Notez que le wait du thread principale est dans une boucle par chance qu'il se reveille sans que l'on ne veuille, la condition du while loop le remet directement en someil.

Comme dernier exercice, nous allons utiliser FUTEX_WAIT_BITSET(2const) et FUTEX_WAKE_BITSET(2const).
Ces derniers sont identique a FUTEX_WAIT(2const) et FUTEX_WAKE(2const), mais rajoute un flag qui permet de seulement reveiller certains threads qui le suporte. Pour se faire reveiller, ces threads doivent partager au moin 1 bit du flag utiliser dans le wake. Voici l'implementation.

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

Rapellez vous que pour que wake_bitset reveille wait_bitset, ils doivent partager un bit. Un wake_bitset(0b110010**1**0) va reveiller un wait_bitset(0b001100**1**0), mais pas un wait_bitset(0b00110101).

Pour voir cette distinction, nous allons creer 2 threads avec les bitsets 1 (0b00000001) et 2 (0b00000010) et les reveiller un apres l'autre.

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
            println!("Thread {} reveille", n);
            awake_threads.fetch_add(1, Release);
        });
    }

    let mut input = String::new();
    while threads_awake.load(Acquire) < 2 {
        input.clear();
        println!("Numero du thread a reveiller: ");
        stdin().read_line(&mut input).unwrap();

        if let Ok(num) = input.trim().parse::<u32>() {
            a.store(1, Release);
            wake_bitset(&a, 1, num);
            sleep(Duration::from_millis(10)); // laisser le temps au fetch_add d'arriver
        }
    }

    println!("tout les threads sont eveilee");
}
```

On peut maintenant reveiller les threads qu'on veut sur demande.

```console
Numero du thread a reveiller:
1
Thread 1 reveille
Numero du thread a reveiller:
2
Thread 2 reveillee
tous les threads sont eveilee
```

On peut vien evidament les reveiller dans le l'ordre inverse

```console
Numero du thread a reveiller:
2
Thread 2 reveille
Numero du thread a reveiller:
1
Thread 1 reveillee
tous les threads sont eveilee
```

{{< box >}}
## Bonus

Vu que le bitset flag peut contenir plusieurs bits a 1, on peut aussi reveiller les 2 threads en meme temps!
En utilisant 3 comme flag, on obtient 0b00000011 ce qui correspond au flag 1 et 2.

ne pas oublier d'augmenter le nombre de threads a reveiller a 2

```rs
wake_bitset(&a, 2, num);
```

```console
Numero du thread a reveiller:
3
Thread 1 reveille
Thread 2 reveille
tout les threads sont eveilee
```

{{< /box >}}

[code source de l'atelier 3](https://github.com/SimonDaign0/TechnoEmergenteRustThreading/blob/main/ateliers/atelier3/src/main.rs)
