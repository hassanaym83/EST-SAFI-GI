# Exercice Fork 2026 - Correction

## Enonce

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int p1, p2, p3;
    printf("M\n");
    p1 = fork();
    if (p1 == 0) {
        printf("U\n");
        p2 = fork();
        if (p2 == 0) {
            printf("S\n");
            p3 = fork();
            if (p3 == 0) {
                printf("I\n");
            } else {
                printf("Q\n");
            }
        } else {
            printf("U\n");
        }
    } else {
        printf("E\n");
        p2 = fork();
        if (p2 == 0) {
            printf("\n");
        } else {
            printf("\n");
        }
    }
    printf("FIN\n");
    return 0;
}
```

### Questions

1. A quoi ressemblerait l'arbre des processus si aucun processus n'a termine ?
2. Executer le programme et verifier vos reponses, puis mettre les PID des processus obtenus lors de l'execution sur l'arborescence.
3. Corriger le code pour garantir que les lettres s'afficheront dans le bon ordre pour former un mot avec un sens.

---

## Correction

## Question 1

### Idee

- On construit l'arbre uniquement a partir des appels `fork()`.
- Chaque `fork()` cree un nouveau processus fils.
- Ici il y a :
  - un premier `fork()` execute par le processus initial
  - un deuxieme `fork()` dans la branche fils
  - un troisieme `fork()` dans la sous-branche du petit-fils
  - un autre `fork()` dans la branche pere

### Arbre des processus

Notons le processus initial `P0`.

- `P0` execute `p1 = fork()` et cree `P1`
- `P1` execute `p2 = fork()` et cree `P2`
- `P2` execute `p3 = fork()` et cree `P3`
- `P0` execute ensuite son propre `p2 = fork()` dans le `else` et cree `P4`

Arborescence :

```text
P0
|- P1
|  `- P2
|     `- P3
`- P4
```

### Nombre total de processus

- Total = 5 processus

### Qui affiche quoi

- `P0` affiche `M`, puis `E`, puis `FIN`
- `P1` affiche `U`, puis `U`, puis `FIN`
- `P2` affiche `S`, puis `Q`, puis `FIN`
- `P3` affiche `I`, puis `FIN`
- `P4` affiche une ligne vide, puis `FIN`

### Remarque importante

- Les lettres visibles qui peuvent former un mot sont : `M`, `U`, `S`, `I`, `Q`, `U`, `E`
- Le mot vise est tres probablement : `MUSIQUE`
- Dans le code actuel, l'ordre n'est pas garanti, car les processus s'executent en concurrence.

---

## Question 2

### Principe

- A l'execution, les PID seront differents a chaque machine et a chaque lancement.
- Il faut reporter les vrais PID obtenus sur l'arbre logique de la question 1.

### Exemple de resultat possible

Supposons :

- `P0 = 3000`
- `P1 = 3001`
- `P2 = 3002`
- `P3 = 3003`
- `P4 = 3004`

Alors l'arbre annote devient :

```text
3000
|- 3001
|  `- 3002
|     `- 3003
`- 3004
```

### Comment verifier sous Linux

- Compiler :

```bash
gcc programme.c -o programme
```

- Executer :

```bash
./programme
```

- Afficher les processus :

```bash
ps -f --forest
```

### Ce qu'il faut verifier

- Le processus initial cree deux fils directs : `P1` puis `P4`
- `P1` cree `P2`
- `P2` cree `P3`

---

## Question 3

### Objectif

- Garantir l'ordre d'affichage des lettres pour obtenir le mot : `MUSIQUE`
- Donc il faut supprimer l'effet de concurrence en ajoutant une synchronisation avec `wait()`.

### Idee de correction

- Le pere doit attendre son fils avant de continuer
- Le fils doit attendre son fils avant de continuer
- Le petit-fils doit attendre son fils avant de continuer
- Ainsi on impose l'ordre logique :
  - `M`
  - `U`
  - `S`
  - `I`
  - `Q`
  - `U`
  - `E`

### Code corrige

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int p1, p2, p3, status;

    printf("M\n");
    p1 = fork();

    if (p1 == 0) {
        printf("U\n");
        p2 = fork();

        if (p2 == 0) {
            printf("S\n");
            p3 = fork();

            if (p3 == 0) {
                printf("I\n");
            } else {
                wait(&status);
                printf("Q\n");
            }
        } else {
            wait(&status);
            printf("U\n");
        }
    } else {
        wait(&status);
        printf("E\n");
    }

    return 0;
}
```

### Pourquoi ce code marche

- Le processus qui doit afficher `Q` attend d'abord que `I` soit affiche
- Le processus qui doit afficher le deuxieme `U` attend que la branche `S-I-Q` finisse
- Le pere attend toute la branche du fils avant d'afficher `E`
- L'ordre devient donc deterministe

### Sortie attendue

```text
M
U
S
I
Q
U
E
```

---

## A retenir

- `fork()` cree un nouveau processus fils
- Sans `wait()`, l'ordre d'affichage entre processus est non deterministe
- Un arbre de processus se construit a partir des appels `fork()` reussis
- `wait()` sert a synchroniser le pere avec la fin d'un fils
- Ici, la correction cherche a imposer l'ordre pour former le mot `MUSIQUE`
