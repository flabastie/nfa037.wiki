* [Home](https://github.com/flabastie/nfa037/wiki)

**Déclaration et affectation pointeur**
```
int VAR1;
int *P = NULL;
P = &VAR1;
```

**Afficher l'adresse d'une variable**
```
printf("%p",&VAR1);
// %p affiche l'adresse en hexadécimal 
// %ld affiche en entier long (génère un warning) 
```

**Contenu stocké à une adresse donnée par un pointeur**

```
int *P1;
// affiche l'adresse pointée
printf("%p",P1);
// affiche le contenu stocké à cette adresse
printf("%d",*P1);
```

**Passage de paramètres par valeurs (sans pointeurs)**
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

**Passage de paramètres par adresse (pointeurs)**

```
#include <stdio.h>
#include <stdlib.h>

**void Permut(int *, int *);**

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
