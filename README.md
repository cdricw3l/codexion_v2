*This project has been created as part of the 42 curriculum by cebouhad*

![Texte alternatif](codexion.png)

## 📖 Description

Codexion est un projet de programmation concurrente en C, utilisant la bibliothèque POSIX Threads (pthread). Inspiré du problème classique des philosophes, il simule plusieurs coders qui doivent partager des ressources limitées, appelées dongles, pour effectuer leurs compilations.

L'objectif est de concevoir un système capable de synchroniser les threads, éviter les interblocages et gérer équitablement l'accès aux ressources, tout en respectant des contraintes temporelles.

Mon implémentation repose sur trois composants principaux :

Les coders : threads exécutant successivement les phases de compilation, debugging et refactoring.

Le scheduler : thread central chargé de traiter les requêtes à l'aide d'une FIFO et de heaps de priorité, selon les politiques FIFO ou EDF.

Le moniteur : thread indépendant chargé de surveiller les deadlines et de détecter les burnouts.

Le projet intègre également un mécanisme de cooldown des dongles, une gestion synchronisée des ressources et un protocole d'arrêt de la simulation.

## ⚙️ Instructions

### Compilation

Le projet nécessite un compilateur C et `make`.

```bash
make
```

### Exécution

```bash
./codexion <coders> <burnout> <compile> <debug> <refactor> <compiles_required> <cooldown> <scheduler>
```

Les durées sont exprimées en millisecondes. Le scheduler accepte `fifo` ou `edf`.

Exemple :

```bash
make run
```

Pour personnaliser les arguments :

```bash
make run ARG="5 800 200 100 100 5 10 fifo"
```

### Vérification mémoire (Linux)

```bash
make run MEMORY_CHECK=1  # Valgrind Memcheck
make run MEMORY_CHECK=2  # Valgrind Helgrind
```

Les rapports sont enregistrés dans `memory_valgind_report.log`.

Le Makefile assure la portabilité des outils de vérification mémoire en utilisant leaks sous macOS.

### Nettoyage

```bash
make clean   # Supprime les fichiers objets
make fclean  # Supprime aussi l'exécutable
make re      # Recompile entièrement le projet
```

## 📚 Resources

### heap queue
https://www.youtube.com/watch?v=HqPJF2L5h9U

# threads
https://man7.org/linux/man-pages/man7/pthreads.7.html. \
https://www.codequoi.com/threads-mutex-et-programmation-concurrente-en-c \
https://www.geeksforgeeks.org/c/multithreading-in-c

### 🤖 AI Usage

L'intelligence artificielle a été utilisée comme partenaire de réflexion.
Mon approche a été de concevoir et d'expérimenter mes propres solutions, puis de confronter mes raisonnements à une analyse critique. L'IA a servi à questionner mes choix, identifier des risques et approfondir ma compréhension. \
L’IA m’a également aidé à générer des cas de test variés afin de vérifier le bon fonctionnement du programme, d’explorer les cas limites et de détecter d’éventuels problèmes de concurrence.

## Blocking cases handled

Codexion utilise un **scheduler centralisé** pour gérer l'attribution des dongles et limiter les problèmes de concurrence.

- **Deadlocks :** le scheduler vérifie la disponibilité des deux dongles avant d'autoriser un coder à compiler. Cette stratégie vise à éviter la condition *hold and wait* de Coffman au niveau des réservations.
- **Starvation :** les requêtes sont organisées dans des heaps de priorité par dongle, selon la politique FIFO ou EDF, afin d'assurer un arbitrage cohérent.
- **Cooldown :** chaque dongle possède un état d'occupation et une information temporelle permettant au scheduler de vérifier sa disponibilité.
- **Burnout :** un thread moniteur indépendant surveille les timestamps des dernières compilations et déclenche l'arrêt lorsqu'une deadline est dépassée.
- **Affichage :** un mutex dédié sérialise les logs pour éviter les écritures concurrentes.
- **Arrêt :** les coders en attente sont réveillés et les requêtes restantes dans la FIFO et les heaps sont nettoyées.

## Thread synchronization mechanisms

La synchronisation repose principalement sur `pthread_mutex_t` et `pthread_cond_t`.

- **Mutex des dongles :** protègent l'accès aux ressources pendant la compilation.
- **Mutex d'état des dongles :** protègent les informations `is_used` et de cooldown.
- **Mutex de FIFO :** synchronise les insertions et retraits de requêtes entre les coders et le scheduler, notamment l'accès à `queue_size`.
- **Variables de condition :** chaque coder possède une condition et un booléen `can_compile`. Le scheduler modifie ce booléen sous mutex, puis réveille le coder avec `pthread_cond_signal()`.
- **Mutex de timestamps :** sécurisent les échanges entre les coders et le moniteur pour la détection des burnouts.
- **Mutex d'état global et d'affichage :** protègent respectivement l'état de la simulation et les messages affichés.

Les coders communiquent avec le scheduler via une **FIFO de requêtes partagée**, tandis que le scheduler leur transmet les autorisations de compilation à l'aide des variables de condition. Cette organisation sépare les décisions d'ordonnancement de l'exécution des compilations.


## Scheduler / coder relationship

![Texte alternatif](src/routines/routine_img/scheduler_thread.png)

## Heaps dongles Managment
![Texte alternatif](src/heap/heap_managment.png)

