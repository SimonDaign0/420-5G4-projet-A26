+++
title = "Veille technologique"
weight = 1
+++

## 1. Premiers prompts et réponses avec un LLM

Afin d'obtenir des sources d'information fiables concernant la portée de notre projet, j'ai choisi de demander à un LLM de résumer les meilleures ressources pour appuyer notre démarche. L'objectif est de vérifier si les sources proposées sont plus pertinentes que celles obtenues via un moteur de recherche traditionnel.

Voici le prompt envoyé à `Google Gemini 3.5 Flash-Lite` :

> [!INFO]
> I want you to tell me where I can find deep knowledge on how OS and async threads work—for example, how an async task scheduler like Tokio works under the hood. I want the information to be credible, like university-level material. I also want the learning experience to follow the same philosophy as _The Rust Programming Language_ book, getting straight to the point without a history lesson first. Let's start with the most relevant source.

{{< Box >}}

{{% details summary="Réponse" %}}

`display equivalent`

### _Rust Atomics and Locks_ by Mara Bos (`marabos.nl/atomics`, free online)

### Why It Matches Your Goal

- **Same practical, hands-on philosophy:** It skips history lessons and dives straight into how threads, locks, atomics, memory ordering, and OS primitives work in Rust—and has you build real synchronization primitives yourself (a spin lock, channels, `Arc`, and a custom mutex/condition variable).
- **Directly bridges threads to runtime internals:** Chapters 1–6 cover thread basics, `Send`/`Sync`, `Arc`/`Mutex`, thread parking, atomics, and memory ordering (`Acquire`/`Release`/`SeqCst`). Chapters 7–9 go under the hood to CPU cache coherence/reordering, OS primitives (like Linux `futex`), and building a mutex without wasting syscalls—the exact mechanics behind multi-threaded queues, thread parking/unparking, and lock-free coordination in a runtime like Tokio.
- **Read it selectively:** If you want a fast thread review before going back to async runtimes, **Chapters 1–3** (plus **Thread Parking** in Chapter 1) give you the core mental model quickly, and you can come back to the build-your-own-primitives chapters whenever you tackle work stealing.

_(If you want an even shorter baseline before that book, **Chapter 16 of The Rust Programming Language ("Fearless Concurrency")** is the quick 20-minute overview of `std::thread`, channels, `Mutex`/`Arc`, and `Send`/`Sync`.)_

{{% /details %}}
{{< /Box >}}

## 2. Analyse critique de la réponse

### La réponse du LLM

Elle est exceptionnelle, puisqu'elle cible exactement le type d'information recherché et précise quels chapitres sont les plus pertinents pour le sujet traité. La source est très fiable et correspond exactement au format souhaité.

### Les premiers résultats de la recherche manuelle

Le moteur de recherche Google retourne majoritairement des articles de blog qui expliquent l'information demandée de manière superficielle et peu pratique, dans un format différent de celui souhaité. Bien que j'aie trouvé des sources universitaires prometteuses, celles-ci ne sont pas présentées dans le contexte de Rust et sont donc moins pertinentes, mais peuvent tout de même servir d'appui secondaire.

### Conclusion

La réponse du LLM fait gagner énormément de temps en pointant directement vers la ressource la plus pertinente tout en éliminant le bruit. La recherche manuelle mène également vers des sources intéressantes, mais moins bien adaptées à la structure recherchée.

## 3. Sources

Les informations principales sur le fonctionnement des _threads_, des _mutex_ ainsi que des autres concepts de bas niveau proviennent des chapitres 1, 2, 3 et 8 du livre [_Rust Atomics and Locks_](https://marabos.nl/atomics/) de Mara Bos.

Les syscalls Linux pour les futex sont basés sur les pages futex du manuel Linux 2.13.3 (`man 2 futex`).

Certains exemples d'implémentations s'appuient sur la [_Rust Standard Library_](https://doc.rust-lang.org/std/).

## 4. Synthèse

Cette veille technologique a permis de trouver un point d'entrée solide sur les aspects pratiques et théoriques du multithreading en Rust. Elle a également permis de résumer les sections les plus pertinentes de la source principale et de suggérer un plan d'étude.

[Table des matières](./notes_de_cours)
