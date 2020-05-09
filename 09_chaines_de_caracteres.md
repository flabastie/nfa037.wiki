### Notion de caractère

* Le type char permet de stocker des nombres compris entre -128 et 127.
* Si l'on utilise le format %c il s'affichera le caractère associé (lettre ou symbole)
* Si l'on utilise le format %d il s'affichera le code ASCII correspondant à ce
caractère.
* Les apostrophes ' ...' sont utilisées pour les caractères.

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    int i;
    for(i-0; i<127; i++)
    {
        printf("ASCII %d : %c \n", i,i);
    }
    return 0;
}
```

### Purge du flux d'entrée

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, const char * argv[]) {
    char L1;
    char L2;
    char buffer; // pour élimination de la fin de chaine
    
    printf("Saisissez une lettre : ");
    scanf("%c",&L1);
    scanf("%c",&buffer); // caractère résiduel mis ds variable buffer
    
    printf("Saisissez une 2ème lettre : ");
    scanf("%c",&L2);
    scanf("%c",&buffer);
    
    printf("Lettre 1: %c\n",L1);
    printf("Lettre 2: %c\n",L2);
    
    return 0;
}
```

### Notion de chaîne de caractères

* Une chaîne de caractères est un tableau de caractères.
* Une chaîne de caractères se termine par le symbole de fin de chaîne "\0"  
* Les guillemets " " sont utilisés pour les chaînes de caractères.

```
char Chaine[] = "Langage"
// le caractère de fin de chaîne est ajouté automatiquement
```

* On ne peut affecter de cette façon qu'en début de programme   
  lors de déclaration de la chaîne de caractères.
* Si l'affectation se réalise plus tard,    
  il faut utiliser une boucle et remplir "les cases du tableau".

Pour afficher une chaîne de caractères on peut soit utiliser : 
* Le format %s pour afficher la chaîne d'un coup
* Le format %c avec une boucle for qui va afficher tous les caractères du tableau

```
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    char MOT[] = "Essai";
    int i;
    printf("Votre mot : %s\n", MOT);
    for(i=0; i<6; i++)
    {
        printf("MOT[%d] : %c\n", i, MOT[i]);
    }
    return 0;
}

// Une chaîne de caractères étant un tableau
// donc le dernier élément est le symbole de fin de chaîne "\0" ;
// pas besoin d'envoyer en argument à une fonction la longueur du tableau :
// le tableau seul suffit
```

### Saisie d'une chaîne de caractères

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, const char * argv[]) {
    char Prenom[30];
    printf("Quel est votre prénom? : ");
    scanf("%s",&Prenom);
    printf("Votre prénom : %s \n", Prenom);
    return 0;
}
```

### Fonctions de bases chaînes de caractères

_int strlen(const char*)_
```
// renvoie un entier longueur de la chaîne
// ne tient pas compte du symbole de fin de chaîne

char Ch1[20] = "Hello!";
return strlen(Ch1); // renvoie 7
```

_char* strchr(char* ch1, int Car);_
```
// reçoit une chaine et un caractère à rechercher
// renvoie un pointeur (adresse) sur 1ère occurence du caractère trouvé
// renvoie NULL si non trouvé

char* strchr ("Bonjour",'o');
// Renvoie l'adresse de la sous-chaîne où est trouvée le premier 'o'
```

_char* strstr(char*, char*);_
```
// reçoit 2 chaînes et renvoie 1 pointeur 
// sur 1ère occurence de la chaîne 2 trouvée dans chaîne 1
// renvoie NULL si non trouvé

char* strstr("Bonjour","jour");
// renvoie l'adresse où est trouvée la chaîne "jour"
```

_int strcmp(const char* , const char*);_

```
// compare 2 chaînes de caractères
// renvoie entier positif si chaîne 1 arrive avant chaîne 2 (ordre alphabétique)
// retourne 0 si les 2 chaînes sont de taille égale

char Ch1[20] = "lo!";
char Ch2[5] = "lo!";
strcmp(Ch1,Ch2);
// retourne 0
```

_char* strcpy(char*, const char*);_

```
// copie une chaîne dans une chaîne
// écrase le contenu de la chaîne 1

char Ch1[20] = "Hel";
char Ch2[5] = "lo!";
printf("%s",strcpy(Ch1,Ch2));
// affiche "lo!"
```

_char* strcat(char* , char* );_

```
// concaténation une chaîne 2 après une chaîne 1
// renvoie le résultat dans chaîne 1

char Ch1[20] = "Hel";
char Ch2[5] = "lo!";
strcat(Ch1,Ch2);
// Ch1 contiendra "Hello!"
// Attention à la taille minimale de Ch1 !
```

### Structure

```
// Création de la structure Date
struct Date { 
    int jour ;
    int mois ;
    int annee ;
};

// Déclaration de variable date1 de type Date
struct Date date1;
```

* Attention : placer un point virgule après accolade fermante
* Lorsqu'on déclarera une variable de ce type,   
  il faut ajouter le mot clé "struct" avant sa déclaration   
* Ne pas confondre création du type et déclaration de la variable


```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    // structure Date
    struct Date {
        int jour;
        int mois;
        int annee;
    };
    // déclaration de variable date1
    struct Date date1;
    
    printf("Saisir le jour : ");
    scanf("%d",&date1.jour);
    printf("Saisir le mois : ");
    scanf("%d",&date1.mois);
    printf("Saisir l'année : ");
    scanf("%d",&date1.annee);
    
    printf("Votre jour est : %d/%d/%d\n", date1.jour, date1.mois, date1.annee);
    return 0;
}
```

* Une structure nouvellement créée pourra être enregistrée   
  dans un fichier d'en-tête xxxx.h (header). 
* Si on ajoute une directive de compilation (#include "xxxx.h")    
  la structure sera connue du programme C. 

### Les types énumérés

* Type de données avec liste finie de valeurs possibles pour celui-ci.
* Les types énumérés n'autorisent pas d'entrées/sorties pour des affectations. 
* Chaque valeur d'énuméré correspond à un nombre que l'on pourra afficher éventuellement.

```
enum Couleurs {
    Vert, Blanc, Rouge
};
// création de variable Color1 qui aura la couleur Rouge
Couleurs Color1 = Rouge;
```

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    // Chaque valeur de la liste énumérée correspond à un nombre.   
    // Par défaut Vert=0, Blanc=1, Rouge=2   
    enum Couleurs {Vert, Blanc, Rouge};
    enum Couleurs Color1 = Rouge;
    
    printf("Numéro de couleur : %d\n", Color1);
    return 0;
}
```

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, const char * argv[]) {
    enum Couleurs {Vert='A', Blanc='B', Rouge='C'};
    enum Couleurs Color1 = Rouge;
    
    printf("Numéro de couleur : %c\n", Color1);
    return 0;
}
```

* On peut boucler sur un énuméré :   

```
Enum Jour{
    Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi, Dimanche 
};
for (Jour1=Lundi ; Jour1<=Dimanche; Jour1++) {...
```

### Utilisation de l'instruction typedef

* Permet d'alléger le programme en n'utilisant plus   
  le type struct ou enum pour les déclarations ultérieures.   
* typedef permet de donner un autre nom à un type existant ou créé.   

```
// Pour ne plus utiliser le mot "Int" pour le type "Entier"   
// mais utiliser un type nommé "Entier" :   
Typedef int Entier;
Entier Var1;
```

```
struct Date { 
   int jour;
   int mois;
   int annee;
};

// normalement
struct Date date1;

// maintenant le type Date correspondra à la structure Date
typedef struct Date Date;

// Déclaration de 2 variables nommées jour1 et jour2 de type Date
Date jour1, jour2;
```

```
Enum Jour{
   Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi, Dimanche 
};

typedef enum Jour Jour; 
// Déclaration de variable de type Jour 
// qui correspond au type enum Jour
Jour Aujourdhui;

// On aurait pu écrire :
Enum { Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi, Dimanche } Jour ;
```


