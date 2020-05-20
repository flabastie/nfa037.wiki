### Listes chainées : Définition

Une liste chaînée est une structure récursive composée de mailons. Chaque maillon est composé de donnée(s) et d'un pointeur vers un autre maillon.

![liste_chain1](https://github.com/flabastie/nfa037/blob/master/00_infos/img/liste_chain1.png)

D symbolise des données, les flèches bleues symbolisent des pointeurs vers le maillon suivant. On parle de liste chaîné car tous les maillons sont chaînés les uns aux autres via des pointeurs. Le dernier pointeur est vide (fin de la liste). La flèche rouge représente un pointeur vers le premier maillon (tête de liste).

### Autre exemple de liste chaînée

![liste_chain1](https://github.com/flabastie/nfa037/blob/master/00_infos/img/liste_chain2.png)

### Structure d'une liste chaînée

Exemple de liste chaînée où chaque maillon est constitué d'un entier (nommé "valeur" et d'un pointeur nommé "suivant").

```
typedef struct Maillon Maillon; 
struct Maillon
{
    int valeur;
    Maillon *suivant; 
}
```

### Création de la liste

```
Maillon *debut = malloc(sizeof(*debut));
```
On crée un pointeur *debut pointant sur un maillon;    
On alloue de la mémoire pour la création du pointeur debut.   

### Exemple 1

On souhaite créer la liste chaînée suivante et l'afficher : 

![liste_chain3](https://github.com/flabastie/nfa037/blob/master/00_infos/img/liste_chain3.png)

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    // création de la structure de la liste
    typedef struct Maillon Maillon;
    struct Maillon
    {
        int valeur;
        Maillon *suivant;
    };
    // création d'un maillon nommé élément 
    // et pointeur nommé debut pointant sur un maillon
    Maillon *element = malloc(sizeof(*element));
    Maillon *debut;
    debut = NULL;
    
    // affectation pour le premier maillon
    element->valeur=10;
    element->suivant=NULL;
    
    // on fait pointer su l'élément
    debut = element;
    
    // affichage
    printf("Liste : %d\n", debut->valeur);
    return 0;
}
```

### Exemple 2 - Insertion en début de liste

Séquence pour un insérer un maillon par le haut :
* Créer un nouveau maillon
* Accrocher la liste existante à la suite du nouveau maillon
* Remonter le pointeur de tête de liste sur le nouveau maillon

```
#include<stdio.h>
#include<stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};

int main() {
    int i=0;
    Maillon *maListe;
    Maillon *maListebis;
    Maillon *element = malloc(sizeof(*element));
    element->valeur = 0;
    element->suivant=NULL;
    maListe = element;
    
    for (i=1; i<4; i++)
    {
        Maillon *element = malloc(sizeof(*element));
        element->valeur = i;
        element->suivant = NULL;
        element->suivant = maListe;
        maListe = element;
    }
    maListebis = maListe;
    
    while (maListebis != NULL)
    {
        printf("%d -> ", maListebis->valeur);
        maListebis = maListebis->suivant;
    }

    printf("NULL\n");
    return 0;
}
```

### Exemple 3 - Insertion en fin de liste

Séquence pour un insérer un maillon par le bas:   
* Créer un nouveau maillon,
* Se déplacer en fin de liste,
* Insérer le maillon.

```
#include <stdio.h>
#include<stdlib.h>

typedef struct Maillon Maillon;
struct Maillon
{
    int valeur;
    Maillon *suivant;
};

int main(int argc, const char * argv[]) {
    int i=0;
    Maillon *maListe ;
    Maillon *maListebis ;
    Maillon *element = malloc(sizeof(*element));
    
    //création du premier maillon
    element->valeur = 3;
    element->suivant=NULL;
    maListe = element;
    
    // duplication de la liste
    maListebis=maListe;

    for (i=2; i>=0;i--) {
        //Création d'un nouveau maillon
        Maillon *element = malloc(sizeof(*element));
        element->valeur = i;
        element->suivant = NULL;
        
        //parcours de la liste
        while (maListebis->suivant != NULL)
        {
            maListebis = maListebis->suivant;
        }
        //branchement du maillon en fin de liste
        maListebis->suivant = element;
        //Remontée de maListebis en tête de liste
        maListebis=maListe;
    }
    
    //affichage de la liste
    while (maListebis != NULL)
    {
        printf("%d -> ", maListebis->valeur);
        maListebis = maListebis->suivant;
    }
    printf("NULL\n");
    return 0;
}
```

### Exemple 4 - Suppression d'un maillon en début de liste

```
#include<stdio.h>
#include<stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};

int main() {
    int i=0;
    Maillon *maListe ;
    Maillon *maListebis ;
    Maillon *element = malloc(sizeof(*element));
    
    //création du maillon 1
    element->valeur = 0;
    element->suivant=NULL;
    maListe = element;
    
    //création de la liste
    for (i=1; i<4;i++) {
        Maillon *element = malloc(sizeof(*element));
        element->valeur = i;
        element->suivant = NULL;
        element->suivant = maListe;
        maListe = element;
    }
    maListebis = maListe;
    
    //affichage de la liste
    while (maListebis != NULL) {
        printf("%d -> ", maListebis->valeur);
        maListebis = maListebis->suivant;
    }
    printf("NULL\n");
    
    //remontée de malistebis en tete de liste
    maListebis = maListe;
    //suppression du maillon de tete
    maListe=maListe->suivant;
    free(maListebis);
    //remontée de malistebis en tête de liste
    maListebis = maListe;
    
    //affichage de la liste finale
    while (maListebis != NULL) {
        printf("%d -> ", maListebis->valeur);
        maListebis = maListebis->suivant;
    }
    printf("NULL\n");
}
```

### Exemple 5 - Fonction d'affichage non récursive

```
#include<stdio.h>
#include<stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};
// Prototype de la fonction affiche
void Affiche (Maillon *);

int main(int argc, const char * argv[]) {
    int i;
    Maillon * maListe;
    Maillon * element = malloc(sizeof(* element));
    element->valeur = 0;
    element->suivant = NULL;
    maListe = element;

    for (i=1; i<4; i++)
    {
        Maillon *element = malloc(sizeof(*element));
        element->valeur = i;
        element->suivant = NULL;
        element->suivant = maListe;
        maListe = element;
    }
    Affiche(maListe);

    return 0;
}

void Affiche(Maillon *liste)
{
    if (liste == NULL)
    {
        printf("Liste vide");
        exit(EXIT_FAILURE);
    }
    while (liste != NULL)
    {
        printf("%d -> ", liste->valeur);
        liste = liste->suivant;
    }
    printf("NULL\n");
}
```

### Exemple 6 - Affichage récursif

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};
// Prototype de la fonction affiche
void Affiche (Maillon *);

int main(int argc, const char * argv[]) {
    int i;
    Maillon *maListe ;
    Maillon *element = malloc(sizeof(*element));
    element->valeur = 0;
    element->suivant=NULL;
    maListe = element;
    
    for (i=1; i<4;i++) {
        Maillon *element = malloc(sizeof(*element));
        element->valeur = i;
        element->suivant = NULL;
        element->suivant = maListe;
        maListe = element;
    }
    Affiche(maListe);
   
    return 0;
 }

void Affiche(Maillon *liste)
{
    if (liste == NULL)
        printf("NULL\n");
    else {
        printf("%d -> ", liste->valeur);
        Affiche(liste->suivant);
    }
}
```

### Exemple 7 - Fonction insertion début

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon * suivant;
};

// Prototype des fonctions
Maillon * Insere (Maillon *, int);
void Affiche (Maillon *);

int main(int argc, const char * argv[]) {
    Maillon *maListe;
    Maillon *element = malloc(sizeof(*element));
    int i;
    element->valeur = 0;
    element->suivant=NULL;
    maListe = element;
    
    for (i=1;i<=4;i++)
        maListe = Insere (maListe,i);
    Affiche(maListe);
    
    return 0;
}

Maillon * Insere (Maillon *liste, int Nb)
{
    Maillon *element = malloc(sizeof(*element));
    if (liste == NULL || element == NULL)
    {
        printf("Liste vide ou maillon vide");
        exit(EXIT_FAILURE);
    }
    element->valeur = Nb;
    element->suivant = liste;
    liste = element;
    return liste;
}

void Affiche(Maillon *liste)
{
    if (liste == NULL) {
        printf("NULL\n");
    }
    else {
        printf("%d -> ", liste->valeur);
        Affiche(liste->suivant);
        return;
    }
}
```
### Exemple 8 - Fonction Suppression premier maillon

```
#include <stdio.h>
#include<stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};

// Prototype des fonctions
Maillon* Insere (Maillon *, int);
Maillon* SupprimeMaillon1(Maillon *);
void Affiche(Maillon *);

int main(int argc, const char * argv[]) {
    Maillon *maListe ;
    Maillon *element = malloc(sizeof(*element));
    int i, nombre;
    
    printf("Saisir un premier entier : ");
    scanf("%d", &nombre);
    
    element->valeur = nombre;
    element->suivant=NULL;
    maListe = element;
    
    for (i=1; i<=4; i++) {
        printf("Saisir un entier : ");
        scanf("%d", &nombre);
        maListe = Insere (maListe,nombre);
    }
    
    printf("Avant suppression : \n");
    Affiche(maListe);
    maListe = SupprimeMaillon1(maListe);
    printf("Apres suppression : \n");
    Affiche(maListe);

    return 0;
}

Maillon* Insere (Maillon *liste, int Nb) {
    Maillon *element = malloc(sizeof(*element));
    if (liste == NULL || element == NULL)
    {
        printf("Liste vide ou maillon vide\n ");
        exit(EXIT_FAILURE);
    }
        element->valeur = Nb;
        element->suivant = liste;
        liste = element;
        return liste;
    }

Maillon * SupprimeMaillon1 (Maillon *liste) {
    Maillon *p = liste;
    if (liste != NULL) {
        p=liste->suivant;
        free(liste);
        return p;
    }
    else
        return NULL;
}

void Affiche(Maillon *liste) {
    if (liste == NULL)
    {
        printf("NULL\n");
        return;
    }
    else {
        printf("%d -> ", liste->valeur);
        Affiche(liste->suivant);
        return;
    }
}
```

### Exemple 9 - Fonction suppression dernier maillon

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Maillon Maillon;
struct Maillon {
    int valeur;
    Maillon *suivant;
};

// Prototype des fonctions
Maillon* Insere (Maillon *, int);
Maillon* SupprimeMaillonLast(Maillon *);
void Affiche(Maillon *);

int main(int argc, const char * argv[]) {
        Maillon *maListe ;
        Maillon *element = malloc(sizeof(*element)); int i, nombre;
        // int val,valAinserer;
    
    printf("Saisir un premier entier : ");
    scanf("%d", &nombre);
    
    element->valeur = nombre;
    element->suivant=NULL;
    maListe = element;
    
    for (i=1; i<=4; i++)
    {
        printf("Saisir un entier : ");
        scanf("%d", &nombre);
        maListe = Insere (maListe,nombre);
    }
    printf("Avant suppression : \n");
    Affiche(maListe);
    maListe = SupprimeMaillonLast(maListe);
    printf("Apres suppression : \n");
    Affiche(maListe);
    
    return 0;
}

Maillon* Insere (Maillon *liste, int Nb) {
    Maillon *element = malloc(sizeof(*element));
    if (liste == NULL || element == NULL)
    {
        printf("Liste vide ou maillon vide\n ");
        exit(EXIT_FAILURE);
    }
    element->valeur = Nb;
    element->suivant = liste;
    liste = element;
    return liste;
}

Maillon * SupprimeMaillonLast (Maillon *liste){
    Maillon *p = liste;
    if (p == NULL)
        return NULL;
    if (p->suivant == NULL)
        return NULL;
    else if (p->suivant->suivant == NULL)
    {
        p->suivant= NULL;
        free(p->suivant);
        return liste;
    }
    else
        SupprimeMaillonLast (p->suivant);
    return liste;
}

void Affiche(Maillon *liste){
    if (liste == NULL)
    {
        printf("NULL\n");
        return;
    }
    else {
        printf("%d -> ", liste->valeur);
        Affiche(liste->suivant);
        return;
    }
}
```

