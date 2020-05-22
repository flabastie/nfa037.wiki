### printf est remplacé par cout <<

```
// c
printf ("la variable A vaut %d \n" , A);

// c++
cout << "la variable A vaut : "<< A << endl ;

// ou bien
cout << "la variable A vaut:"<< A << "\n";
```

### scanf est remplacé par cin>>

```
// c
scanf ("%d " , &A) ;

// c++
cin >> A ;
```

### malloc remplacé par new

```
// c
Maillon *P = malloc (sizeof(*P));

// c++
Maillon *P = New (Maillon);

// allocation d'un tableau de 100 entiers
int *Tab= new int [100];
```

### free remplacé par delete

```
// c
free(P);

// c++
delete P ;

// destruction d'un tableau Tab de 100 entiers
delete [ ] Tab;

```

### Exemple 1 - do while

```
#include <iostream>
#include <cstdio>
#include <cstdlib>
using namespace std;

int main(int argc, const char * argv[]) {
    int nb;
    
    do{
        cout << "Quel entier voulez-vous saisir ? " << endl;
        cin >> nb;
    } while (nb<0);
    cout << "Vous avez saisi l'entier : " << nb << endl;
    
    return 0;
}
```

### Exemple 2 - test conditionnel

```
#include <iostream>
#include <cstdlib>
#include <cstdio>
using namespace std;

int max(int a, int b)
{
    if(a>b)
        return a;
    else
        return b;
}

int main(int argc, const char * argv[]) {
    int x, y;
    cout << "Saisir l'entier 1 " << endl;
    cin >> x;
    
    do {
        cout << "Saisir l'entier 2 " << endl;
        cin >> y;
    } while (y==x);
    
    cout << "Plus grand : " << max(x,y) << "\n";
    return 0;
}
``` 

### Exemple 3 - Fonction & Tableau

```
#include <iostream>
#include <cstdlib>
#include <cstdio>
#include <vector>
using namespace std;

int PlusGrand(vector<int> Tab)
{
    int Max = Tab[0];
    if(Tab.size() == 0)
    {
        cout << "Tableau vide " << endl;
        return -1;
    }
    
    for(int i=0; i<Tab.size(); i++)
        if(Tab[i] > Max)
            Max = Tab[i];
    return Max;
}

vector<int> Saisie(int nb)
{
    vector<int> T(nb,0);
    
    for(int i=0; i<nb; i++)
    {
        cout << "Saisir un entier : ";
        cin >> T[i];
    }
    return T;
}

int main(int argc, const char * argv[]) {
    int nb;
    cout << "Nombre d'entiers dans le tableau ? ";
    cin >> nb;
    
    vector<int> T(nb,0);
    T=Saisie(nb);
    cout << "Valeur la plus grande : " << PlusGrand(T) << endl;
    
    return 0;
}
```
