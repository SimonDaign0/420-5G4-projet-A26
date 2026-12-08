+++
title = "Chapitre 3. POSIX et Futex"
weight = 4
+++

Dans ce chapitre nous allons voir brievement comment notre langage de programation peut communiquer avec le systeme d'exploitation pour performer des operations avec les threads. Il va etre le plus cours et concit possible pour qu'on puisse directement explorer le sujet en faisant l'atelier assiste du manuel linux.

## Posix

Pour parler avec le systeme d'exploitation, un programme doit generallement appeller certaines instructions du processeur qui s'appelle syscall sur cetaines architectures. Par exemple, voici comment imprimer "Hello world" a la console sur x86_64_linux en assembleur asm.

```asm
global _start

_start:
    mov rax, 1          ; instruction ecriture
    mov rdi, 1          ; stdout
    mov rsi, msg        ; l'adresse du string
    mov rdx, 15         ; la longueur du string
    syscall

    mov rax, 60         ; sys_exit
    syscall

msg: .asciz "Hello, world!\n" ; le string
```

Heureusement, nous n'avons pas besoin d'ecrire chacun de nos syscalls en assembleur (Meme si rust supporte l'assembleur comme `std::arch::asm`). Grace au standard POSIX (Portable Operating System Interface), les systeme d'exploitation Unix supporte des fonctions standardisee qui permette certains syscalls directe comme open(). Linux etant un system Unix suporte la libraire C `libc` qui est standardisee par POSIX et offre l'interface plus haut niveau. Pour plus d'information sur POSIX, vous pouvez ouvrir un terminal sur linux et ouvrir directement le manuel en entrant `man posix`.

Vu que libc ne fait pas parti de la `std` de rust, nous pouvons l'importer en tant que crate externe avec `cargo add libc`.

/cargo.toml

```toml
[dependencies]
libc = "0.2.191"
```

## Futex

Pour manipuler les threads, on peut utiliser specifiquement le Futex syscall. Si on ouvre la page du manuel sur les futex en entrant `man futex` dans un terminal, on peut voir quelque foncitonalitees.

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

allons essayer directement d'experimenter avec celle-ci dans

### [Atelier 3. Futex](../ateliers/at3)
