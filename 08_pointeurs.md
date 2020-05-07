* [Home](https://github.com/flabastie/nfa037/wiki)

### Déclaration et affectation pointeur
```
int VAR1;
int *P = NULL;
P = &VAR1;
```

### Afficher l'adresse d'une variable
```
printf("%p",&VAR1);
// %p affiche l'adresse en hexadécimal 
// %ld affiche en entier long (génère un warning) 
```

### Contenu stocké à une adresse donnée par un pointeur

```
int *P1;
// affiche l'adresse pointée
printf("%p",P1);
// affiche le contenu stocké à cette adresse
printf("%d",*P1);
```

### Passage de paramètres par valeurs (sans pointeurs)
```
#include <stdio.h>
#include <stdlib.h>

int Somme(int VAR1, int VAR2)
{
    return (VAR1 + VAR2);
}

int main(int argc, const char * argv[]) {
    int a, b;
    printf("Saisir la valeur de a : ");
    scanf("%d",&a);
    printf("Saisir la valeur de b : ");
    scanf("%d",&b);
    printf("Somme de %d + %d = %d\n", a, b, Somme(a,b));
    return 0;
}
```

### Passage de paramètres par adresse (pointeurs)

```
#include <stdio.h>
#include <stdlib.h>

void Permut(int *, int *);

int main(int argc, const char * argv[]) {
    int A, B;
    printf("Saisir la valeur de A : ");
    scanf("%d",&A);
    printf("Saisir la valeur de B : ");
    scanf("%d",&B);
    Permut(&A,&B);
    printf("A vaut %d\n", A);
    printf("B vaut %d\n", B);
    return 0;
}

void Permut(int* VAR1, int* VAR2)
{
    int tampon;
    tampon = *VAR1;
    *VAR1 = *VAR2;
    *VAR2 = tampon;
}
```

### Opérations sur les pointeurs

```
int A = 5;
int *P = Null;
int *Q = Null;

P = &A;
Q = P+1;

// *P est le contenu pointé par P (ici contenu de A)
// P+1 est l'adresse suivante, décalée de 4 octets (décalage d'un entier)
// ++P on modifie le pointeur P de 4 octets (car pointeur sur entier)
// Q=P+1 : Q a en mémoire l'adresse stockée par P décalée de 4 octets
// Q-P affichera le nombre d'octets séparant les adresses pointées par P et Q

// affiche le contenu pointé par P
printf("%d", *P) 
// affiche le contenu pointé 4 octets après l'adresse en mémoire dans P
printf ("%d", *(P+1))
// on décale de 4 octets l'adresse en mémoire dans P 
// puis on affiche le nouveau contenu pointé par P
printf ("%d", *(++P))
```

### Pointeurs sur tableaux

```
int T[5] = {10,11,12,13,14}
int *P;
P = T;

// affiche le contenu de T[0] c'est-à-dire 10
printf("%d",*P);
// Affiche le contenu de T[3] (décalage de 3 entiers)
printf("%d",*(P+3));
// Affiche le contenu de T[1] (pointeur P est modifié)
printf("%d",*(++P));
```

```
#include <stdio.h>
#include <stdlib.h>

// exemple sans pointeur
int main()
{
    int i;
    float T[5] = {1.1, 1.2, 1.3, 1.4, 1.5}
    for(i-0; i<5; i++)
    {
        printf("%d\t",T[i]);
    }
return 0;
}
```

```
#include <stdio.h>
#include <stdlib.h>

// exemple avec pointeur
int main()
{
    int i;
    float * p;
    float T[5] = {1.1, 1.2, 1.3, 1.4, 1.5}
    p=T;
    // p pointe sur le tableau. Equivalent à p = &T[0]
    for(i-0; i<5; i++)
    {
        printf("%d\t",p[i]);
    }
return 0;
}
```

```
#include <stdio.h>
#include <stdlib.h>

// autre solution avec pointeur
int main()
{
    int i;
    float *p;
    float T[5] = {1.1, 1.2, 1.3, 1.4, 1.5}
    p=T;
    for(i-0; i<5; i++)
    {
        printf("%d\t",*p);
        p++;
    }
return 0;
}
```

### Pointeurs sur chaînes de caractères

En C, une chaîne de caractères est un tableau de caractères dont le dernier élément est '\0' (fin de chaîne)

```
#include <stdio.h>
#include <stdlib.h>

// exemple sans pointeur
int main()
{
    int i;
    // déclaration de la chaîne ch
    char *ch;
    // on affecte les 7 caractères suivants à ch
    ch = "Salut!";
    for(i=0; ch[i]!='\0'; i++)
    {
        printf("%c",ch[i]);
    }
    return 0;
}
```

```
#include <stdio.h>
#include <stdlib.h>

// exemple avec pointeur
int main()
{
    int i;
    // déclaration de la chaîne ch
    char *ch;
    // on affecte les 7 caractères suivants à ch
    ch = "Salut!";
    for(i=0; i<7; i++)
    {
        printf("%c",*ch);
    }
    return 0;
}
```

### Pointeurs sur fichier

```
// création pointeur sur fichier sans pointage
FILE* fic = NULL;

// association de Fichier1.txt au pointeur fic
fic = fopen("Fichier1.txt","a");

// la fonction fopen retourne dans fic l'adresse du début de fichier
// une fois ce dernier ouvert, et NULL s'il ne peut pas être ouvert
```

### Gestion de la mémoire

**int * tab = NULL; **
...  
**tab = malloc(taille * sizeof(int));**
...   
**free(tab)**

```
#include<stdio.h> 
#include<stdlib.h>

int main() {
    int Nb = 0; 
    int i ;
    int* Prix = NULL;
    printf("Nombre de prix à saisir ? "); 
    scanf("%d", &Nb);
    
    if (Nb > 0) 
    {
        Prix = malloc (Nb * sizeof(int)); 
        if (Prix != NULL)
        {
            // saisie valeurs tableau Prix
            for (i = 0 ; i < Nb ; i++)
            {
                printf("Prix numéro %d ? \n ", i + 1); 
                scanf("%d", &Prix[i]);
            }
            // affichage valeurs tableau Prix
            printf("Prix saisis :\n");
            for (i = 0 ; i < Nb ; i++) 
                printf("%d \n", Prix[i]);
            free(Prix);
         } 
    }
return 0;
```

