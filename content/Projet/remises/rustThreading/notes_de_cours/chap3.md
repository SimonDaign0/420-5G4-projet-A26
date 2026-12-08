+++
title = "Chapitre 3. POSIX et Futex"
weight = 4
+++

Dans ce chapitre, nous allons voir brièvement comment notre langage de programmation peut communiquer avec le système d'exploitation pour performer des opérations avec les threads. Il va être le plus court et concis possible pour qu'on puisse directement explorer le sujet en faisant l'atelier assisté du manuel Linux.

## POSIX

Pour parler avec le système d'exploitation, un programme doit généralement appeler certaines instructions du processeur qui s'appellent littéralement syscall sur certaines architectures. Par exemple, voici comment imprimer "Hello, world!\n" à la console sur x86_64 Linux en assembleur (asm) :

```asm
global _start

_start:
    mov rax, 1                  ; instruction écriture
    mov rdi, 1                  ; stdout
    mov rsi, msg                ; l'adresse du string
    mov rdx, 15                 ; la longueur du string
    syscall

    mov rax, 60                 ; sys_exit
    syscall

msg: .asciz "Hello, world!\n"   ; le string
```

Heureusement, nous n'avons pas besoin d'écrire chacun de nos syscalls en assembleur (même si Rust supporte l'assembleur avec std::arch::asm). Grâce au standard POSIX (Portable Operating System Interface), les systèmes d'exploitation Unix supportent des fonctions standardisées qui permettent certains syscalls directs comme open(). Linux étant un système Unix, il supporte la librairie C libc qui est standardisée par POSIX et offre une interface plus haut niveau.

Vu que libc ne fait pas partie de la std de Rust, nous pouvons l'importer en tant que crate externe avec la commande `cargo add libc`.

**Cargo.toml**

```toml
[dependencies]
libc = "0.2.191"
```

## Futex

Pour manipuler les threads, on peut utiliser spécifiquement le syscall Futex. Si on ouvre la page du manuel sur les futex en entrant la commande `man futex` dans un terminal, on peut voir quelques fonctionnalités :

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

Allons essayer directement d'expérimenter avec celles-ci dans :

## [Atelier 3. Futex](../ateliers/at3)
