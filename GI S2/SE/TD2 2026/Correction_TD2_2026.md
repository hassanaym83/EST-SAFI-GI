# TD2 - Creation des processus

## Exercice 1

### Enonce

```c
#include <stdio.h>
#include <unistd.h>
int main(void) {
    int p;
    p = fork();
    if (p < 0) {
        printf("Erreur de creation\n");
    } else if (p == 0) {
        printf("Je suis le fils, pid = %d, ppid = %d\n", getpid(), getppid());
    } else {
        printf("Je suis le pere, pid = %d, fils = %d\n", getpid(), p);
    }

    printf("Fin processus pid = %d\n", getpid());
    return 0;
}
```

1. Sans executer le programme, lister toutes les lignes qui peuvent s'afficher a l'ecran et expliquer pour chaque ligne quel processus l'affiche (pere ou fils).
2. Donner le nombre minimum et le nombre maximum de lignes qui seront affichees a l'ecran lors d'une execution. Justifier.
3. Expliquer pourquoi on ne peut pas prevoir dans quel ordre le pere et le fils affichent leurs lignes.

### Correction

#### Q1

Pere:

- `printf("Je suis le pere, pid = %d, fils = %d\\n", getpid(), p);`
- `printf("Fin processus pid = %d\\n", getpid());`

Fils:

- `printf("Je suis le fils, pid = %d, ppid = %d\\n", getpid(), getppid());`
- `printf("Fin processus pid = %d\\n", getpid());`

Si `fork()` echoue:

- `printf("Erreur de creation\\n");`

#### Q2

Reponse courte et directe:

- Minimum = 2 lignes
- Maximum = 4 lignes

Justification:

- Si `fork()` echoue: le processus unique affiche `Erreur de creation` puis `Fin processus` => 2 lignes.
- Si `fork()` reussit: pere et fils affichent chacun 2 lignes => 4 lignes.

#### Q3

On ne peut pas prevoir l'ordre a cause de la concurrence:

- Apres `fork()`, pere et fils sont deux processus independants
- L'ordonnanceur du systeme decide qui execute a chaque instant
- Sans synchronisation (`wait`, semaphore, etc.), l'ordre est non deterministe

---

## Exercice 2

### Enonce

```c
#include <stdio.h>
#include <unistd.h>
int main(void) {
    printf("X\n");
    fork();
    printf("Y\n");
    fork();
    printf("Z\n");
    return 0;
}
```

1. Tracer l'arborescence des processus creee par ce programme apres l'execution des deux appels a `fork()`.
2. Proposer un exemple d'affichage possible a l'ecran.

### Correction

#### Q1 - Arborescence

Notons le processus initial `P0`.

- Premier `fork()`:
  - `P0` cree `P1`
- Deuxieme `fork()` execute par `P0` et `P1`:
  - `P0` cree `P2`
  - `P1` cree `P3`

Arborescence finale:

```text
P0
|- P1
|  `- P3
`- P2
```

Total processus = 4.

#### Q2 - Exemple d'affichage possible

Comptages:

- `X` s'affiche 1 fois
- `Y` s'affiche 2 fois
- `Z` s'affiche 4 fois

Un exemple valide:

```text
X
Y
Y
Z
Z
Z
Z
```

Remarque: l'ordre exact peut changer d'une execution a l'autre.

---

## Exercice 2 bis

### Enonce

```c
#include <stdio.h>
#include <unistd.h>
int main(void) {
    printf("X\n");
    fork();
    printf("Y\n");
    fork();
    printf("Z\n");
    fork();
    printf("T\n");
    return 0;
}
```

1. Tracer l'arborescence des processus creee par ce programme apres l'execution des trois appels a `fork()`.
2. Proposer un exemple d'affichage possible a l'ecran.

### Correction

#### Q1 - Arborescence

Notons le processus initial `P0`.

- Premier `fork()`:
  - `P0` cree `P1`
- Deuxieme `fork()` execute par `P0` et `P1`:
  - `P0` cree `P2`
  - `P1` cree `P3`
- Troisieme `fork()` execute par `P0`, `P1`, `P2`, `P3`:
  - `P0` cree `P4`
  - `P1` cree `P5`
  - `P2` cree `P6`
  - `P3` cree `P7`

Arborescence finale:

```text
P0
|- P1
|  |- P3
|  |  `- P7
|  `- P5
|- P2
|  `- P6
`- P4
```

Total processus = 8.

#### Q2 - Exemple d'affichage possible

Comptages:

- `X` s'affiche 1 fois
- `Y` s'affiche 2 fois
- `Z` s'affiche 4 fois
- `T` s'affiche 8 fois

Un exemple valide:

```text
X
Y
Y
Z
Z
Z
Z
T
T
T
T
T
T
T
T
```

Remarque: l'ordre exact peut changer d'une execution a l'autre.

---

## Exercice 3

### Enonce

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int x = 3, y = 7, z;
    printf("1) Avant fork : x = %d, y = %d, z = %d\n", x, y, z);

    int p = fork();

    if (p == 0) {
        z = 0;
        x = x + 5;
        y = y - 2;
        printf("2) Fils : x = %d, y = %d, z = %d\n", x, y, z);
    } else if (p > 0) {
        z = 1;
        x = x - 1;
        y = y + 4;
        printf("3) Pere : x = %d, y = %d, z = %d\n", x, y, z);
    }

    printf("4) Fin pid=%d : x = %d, y = %d, z = %d\n", getpid(), x, y, z);
    return 0;
}
```

On suppose que `fork()` reussit:

1. Proposer un schema memoire simple (avant/apres `fork`) pour illustrer l'evolution de l'espace memoire.
2. En justifiant, indiquer les valeurs de `x`, `y`, `z` dans le pere et dans le fils au moment de chaque `printf`.

### Correction

#### Q1 - Schema memoire simple

Avant `fork()`:

- Un seul processus
- Variables: `x=3`, `y=7`, `z` non initialisee

Apres `fork()`:

- Deux processus avec espaces memoire separes (copie logique)
- Pere: ses propres `x, y, z`
- Fils: ses propres `x, y, z`
- Modifier une variable dans le fils ne modifie pas celle du pere, et inversement

#### Q2 - Valeurs aux `printf`

`printf 1` (avant `fork`, execute une seule fois):

- `x=3`, `y=7`, `z` indeterminee (non initialisee)

Dans le fils (`p==0`):

- Apres modifications: `x=8`, `y=5`, `z=0`
- `printf 2` affiche: `x=8, y=5, z=0`
- `printf 4` du fils affiche aussi: `x=8, y=5, z=0`

Dans le pere (`p>0`):

- Apres modifications: `x=2`, `y=11`, `z=1`
- `printf 3` affiche: `x=2, y=11, z=1`
- `printf 4` du pere affiche aussi: `x=2, y=11, z=1`

Remarque:

- L'ordre relatif entre `printf 2`, `printf 3` et les deux `printf 4` depend de l'ordonnanceur.

---

## Exercice 4

### Enonce

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int pid, status;

    printf("M\n");
    pid = fork();
    if (pid == 0) {
        printf("F\n");
        exit(0);
    } else {
        printf("P\n");
        wait(&status);
        printf("Q\n");
    }

    printf("X\n");
    exit(0);
}
```

1. Sans executer le programme, lister toutes les lettres qui peuvent apparaitre a l'ecran (`M`, `F`, `P`, `Q`, `X`), en precisant pour chacune quel processus (pere ou fils) l'affiche, puis proposer une sequence possible d'affichage.
2. Expliquer le role de `wait` dans ce programme sur l'ordre d'affichage.

### Correction

#### Q1

Qui affiche quoi:

- Pere: `M`, `P`, `Q`, `X`
- Fils: `F`

Contraintes d'ordre:

- `M` est toujours en premier (avant `fork`)
- `Q` est toujours apres `F` (car `wait`)
- `X` ici est affiche par le pere seulement (le fils fait `exit(0)` avant)

Sequences possibles (exemples):

- `M P F Q X`
- `M F P Q X`

#### Q2 - Role de `wait`

`wait(&status)` force le pere a attendre la fin du fils avant de continuer.

Effet sur l'ordre:

- Sans `wait`, `Q` pourrait apparaitre avant `F`
- Avec `wait`, `Q` ne peut apparaitre qu'apres la fin du fils (donc apres `F`)
- `wait` introduit une synchronisation pere/fils et evite les zombies

---

## Version DS express adaptee au style du prof (QCM, 4 choix)

Pattern cible (style prof):

- Question indirecte, pas de formulation scolaire directe
- Pieges de mots (`pret`/`admis`, `fini`/`bloque`, `pere`/`fils`)
- QCM 4 choix, souvent avec 2 choix proches

### Bloc A - Concepts generaux processus/fork

1. Quand un processus se duplique, le pere recupere:

- A) 0
- B) le PID du fils
- C) son propre PID
- D) le PPID du fils
- Reponse:
  - Bonne reponse: B)

2. Si la creation d'un processus echoue, la valeur de retour de l'appel est en general:

- A) 0
- B) 1
- C) -1
- D) le PID du pere
- Reponse:
  - Bonne reponse: C)

3. Deux processus issus d'une duplication s'executent:

- A) forcement dans un ordre fixe
- B) selon la decision de l'ordonnanceur
- C) toujours fils puis pere
- D) toujours pere puis fils
- Reponse:
  - Bonne reponse: B)

### Bloc B - Mini-exemples de comptage

4. Exemple: `printf("A"); fork(); printf("B");`
   Le nombre de `B` affiche est:

- A) 1
- B) 2
- C) 3
- D) 4
- Reponse:
  - Bonne reponse: B)

5. Exemple: trois appels `fork()` executes par tous les processus actifs.
   Le nombre final de processus est:

- A) 4
- B) 6
- C) 8
- D) 12
- Reponse:
  - Bonne reponse: C)

6. Exemple: `printf("X"); fork(); printf("Y"); fork(); printf("Z");`
   Le nombre de `Z` affiche est:

- A) 2
- B) 3
- C) 4
- D) 8
- Reponse:
  - Bonne reponse: C)

### Bloc C - Memoire et etats

7. Apres duplication, modifier une variable dans le fils:

- A) modifie aussi la variable du pere
- B) ne modifie que la copie du fils
- C) bloque le pere
- D) annule la duplication
- Reponse:
  - Bonne reponse: B)

8. Une variable locale non initialisee avant affichage est:

- A) toujours 0
- B) toujours -1
- C) indeterminee
- D) egale au PID
- Reponse:
  - Bonne reponse: C)

9. Le passage "pret -> en execution" depend principalement:

- A) de `printf`
- B) de l'ordonnanceur
- C) du `return`
- D) de `getppid`
- Reponse:
  - Bonne reponse: B)

### Bloc D - Synchronisation avec wait

10. Le role principal de `wait` dans le pere est de:

- A) creer un fils
- B) ralentir volontairement le CPU
- C) attendre la fin d'un fils
- D) changer le PID du pere
- Reponse:
  - Bonne reponse: C)

11. Sans `wait`, une ligne du pere placee apres un `fork`:

- A) apparait toujours apres la ligne du fils
- B) apparait toujours avant la ligne du fils
- C) peut apparaitre avant ou apres la ligne du fils
- D) ne s'affiche jamais
- Reponse:
  - Bonne reponse: C)

12. Un processus zombie apparait typiquement quand:

- A) le fils se termine et le pere ne recupere pas son statut
- B) le pere appelle `wait`
- C) le pere se termine en premier
- D) aucun `fork` n'est execute
- Reponse:
  - Bonne reponse: A)

13. Lequel de ces enonces decrit le mieux un processus zombie?

- A) processus en cours d'execution qui consomme beaucoup CPU
- B) processus termine, encore present dans la table des processus
- C) processus bloque en attente disque
- D) processus sans pere et sans PID
- Reponse:
  - Bonne reponse: B)

14. Quel mecanisme permet au pere d'eviter l'accumulation de zombies?

- A) `sleep()`
- B) `kill()` sur lui-meme
- C) `wait()` / `waitpid()`
- D) `getpid()`
- Reponse:
  - Bonne reponse: C)

### Grille flash a memoriser

- `fork` reussi: pere -> PID fils, fils -> 0
- `fork` echoue: retour -1
- Avec `n` duplications globales: total processus `2^n`
- Sans synchro: ordre d'affichage non deterministe
- `wait`: synchronise pere/fils et limite les zombies

### A retenir

- Un processus zombie est un processus fils deja termine, mais dont le pere n'a pas encore recupere le statut de fin avec `wait()` ou `waitpid()`.
- Il n'execute plus de code, mais garde une entree dans la table des processus (PID + statut) tant que le pere ne l'a pas collecte.
