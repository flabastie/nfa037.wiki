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

