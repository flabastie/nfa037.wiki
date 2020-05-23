### Exemple 1 - classe point

```
#include <cstdio>
#include <cstdlib>
#include <iostream>
using namespace std;

class Point {
    // Variables d'instance
    int x;
    int y;
    int z;
    
    // méthodes
    public : void Saisie () {
        cout << "Saisir l'abscisse du point ";
        cin >> this->x;
        cout << "Saisir l'ordonnee du point ";
        cin >> this->y;
        cout << "Saisir la cote du point ";
        cin >> this->z;
    }
    
    public : void Affiche () {
        cout <<"Abscisse : " << this->x << "\n";
        cout <<"Ordonnee : " << this->y << "\n";
        cout <<"Cote : " << this->z << "\n";
    }
    
}; // fin classe point

int main() {
    // Déclaration d'instance de la classe
    Point Omega;
    
    // appel des méthodes
    Omega.Saisie();
    Omega.Affiche();
    
    return 0;
}
```

### Exemple 2 - Constructeur

```
#include <cstdio>
#include <cstdlib>
#include <iostream>
using namespace std;

class Point {
    // Variables d'instance
    int x;
    int y;
    int z;
    
    // constructeurs
    public : Point () {
        this->x = 3;
        this->y = 2;
        this->z = 1;
    }
    
    public : Point (int a, int b , int c) {
        this->x = a;
        this->y = b;
        this->z = c;
    }
    
    // méthodes
    public : void Saisie () {
        cout << "Saisir l'abscisse du point ";
        cin >> this->x;
        cout << "Saisir l'ordonnee du point ";
        cin >> this->y;
        cout << "Saisir la cote du point ";
        cin >> this->z;
    }
    
    public : void Affiche () {
        cout << "Abscisse : " << this->x << "\n";
        cout << "Ordonnee : " << this->y << "\n";
        cout << "Cote : " << this->z << "\n\n";
    }
    
}; // fin classe point

int main() {
    // Déclaration d'instance de la classe sans paramètres
    Point Omega;
    //Déclaration d'une instance de la classe avec le constructeur surchargé
    Point Omegabis (10,20,30);
    
    // appel des méthodes
    cout << "Omega : \n";
    Omega.Affiche();
    cout << "Omegabis : \n";
    Omegabis.Affiche();
    
    return 0;
}
```

### Destructeur en C++ et allocation dynamique

Un destructeur est une méthode sans type de retour, commençant par un tilde (~). Le destructeur porte toujours le même nom que la classe et ne comporte pas de paramètre. L'absence de paramètre entraîne qu'un destructeur ne peut donc pas être surchargé : Une classe ne possèdera donc qu'un et un seul destructeur. Au niveau du programme principal ou d'une méthode, le destructeur est appelé par l'instruction delete suivi du nom de l'objet : on n'appelle jamais directement le destructeur.

L'objet, lorsqu'il est instancié possède sa propore zone de mémoire ; lorsqu'on le détruire il conviendra de libérer cette même zone de mémoire. Un destructeur n'est appelé (via l'instruction delete) que pour libérer la mémoire en détruisant un objet créé dynamiquement au départ, avec une instruction de type new().
L'utilisation de destructeurs permet d'éviter des "fuites de mémoire".

```
// A insérer éventuellement dans la classe, après le(s) constructeur(s).
~ Point ()
{}

// Autre écriture externe à la classe Point   
Point :: ~ Point ()
{}

// Destruction d'un objet Omega 
Delete Omega ;
```

### Autre exemple: destruction de tableau

``` 
int * Tab = new int [100];

// On détruit un tableau de 100 entiers
// le destructeur est appelé 100 fois
delete [ ] Tab
```

### Public / Private / Protected

**Private**   
Les méthodes et variables d'instance "private", ne sont accessibles qu'à partir de méthodes appartenant à la même classe. Même le main () ne peut y accéder ! Par défaut, les variables d'instance sont de type "private".

**Public**   
Les méthodes et variables d'instance "public", sont accessibles à partir de méthodes de la classe ou extérieures à la classe.

**Protected**   
Les méthodes et variables d'instance "protected" sont accessibles par toute méthode de la classe ou d'une classe qui lui est dérivée (notion abordée lors du paragraphe sur l'héritage)

### Exemple 3 - getters & setters

```
#include <iostream>
using namespace std;

class Entreprise {
    private: int CA;
    
    public:
    
    // Setter Set_CA
    void Set_CA(int New_CA) {
        CA = New_CA;
    }
    // Getter Get_CA
    int Get_CA() {
        return CA;
    }
    
}; // fin de classe

int main() {
    Entreprise Ma_Boite;
    Ma_Boite.Set_CA(1000000);
    cout << "Le chiffre d'affaire en euros est de : " << Ma_Boite.Get_CA() << endl;
    return 0;
}
```

### Méthodes statiques et non statiques

```
public static bool Compare (int a , int b)
{
   return (a==b); 
}
```

### Headers et programmes C++

Il est possible de déclarer des fonctions, des variables dans un fichier d'en-tête (header) séparé (fichier d'extension .h) et d'écrire le programme source C+ + dans un autre fichier d'extension .cpp.

Ce programme principal devra néanmoins comporter au tout début une directive de compilation visant à inclure le fichier d'en- tête (# include) ; 

Lors de la précompilation ces fichiers d'en-tête seront ajoutés au programme source et l'ensemble sera compilé pour générer un fichier objet. C'est ce qui est réalisé quand, en début de programme, on écrit des lignes comme: #include <cstdio> ; #include <cstdlib> ; #include <iostream>.

### Classes et programme principal

On prendra l'habitude de séparer le programme principal des classes :

* **header** avec classe, variables d'instance et prototypes des méthodes (fichier d'extension .h)
* **fichier source** C++ avec corps des fonctions membres et les constructeurs.    
  (Fichier d'extension.cpp et même nom que la classe)    
  Et référence au header grâce à une directive de compilation du type :   
  ```# include "header.h"```  en début de programme.
* **main()** comportera également une directive de compilation du type :    
  ```# include "header.h"``` en début de programme.

**Nombre.h** (classe)
```
class Nombre{
    // variables d'instance private:
    int num;
    
    public:
    // constructeur Nombre
    Nombre(int n);
    // Getter getNombre
    int GetNombre();
};
```

**Nombre.cpp**

```
#include <stdio.h>
#include "Nombre.h"

//implémentation du constructeur
Nombre::Nombre(int n): num(n) {}

//implémentation du getter
int Nombre::GetNombre()
{
    return num;
}
```

**main.cpp**

```
#include <iostream>
#include "Nombre.h"
using namespace std;

int main() {
    // Création de l'objet Nb et envoi de 44 au constructeur
    Nombre Nb(44);
    
    // Récupération et affichage de la valeur de Nb grâce au getter
    cout << Nb.GetNombre() << endl;
    return 0;
}
```

### Compilation séparée

La compilation, on l'a déjà vu, permet de générer un fichier objet (.o) puis l'édition de liens génère un fichier (.out) exécutable par la machine ; sous réserve d'absence d'erreurs.
Lorsque l'on dispose de plusieurs fichiers sources en parallèle il est possible de les compiler de façon séparée pour générer de multiples fichiers objets. Il faudra ensuite expliciter à l'éditeur de liens quels sont les fichiers objet à lier. Cette technique peut faire gagner du temps en évitant de recompiler des codes sources existants et déjà compilés. Néanmoins, plusieurs difficultés vont apparaitre comme connaître le bon ordre de compilation des codes sources (afin que les variables, fonctions soient bien reconnus par le compilateur) et connaître l'ensemble des fichiers dont aura besoin l'éditeur de liens pour générer l'exécutable.

### Espace de noms

En C++, il est possible de créer des espaces de noms dans lesquels seront encapsulées des données. On pourra alors utiliser des variables, des constantes, des fonctions, des classes de même nom dans des espaces de noms différents ou à l'extérieur de ces derniers sans qu'il y ait pour autant homonymie. On utilisera l'opérateur de portée :: lorsqu'on parlera des variables ou constantes définies dans l'espace de noms.

```
// Exemple : 
NameSpace::V2 = 3; 
// on affecte 3 à la variable V2 de l'espace de noms NameSpace
```

### Exemple espace de noms 1

```
#include <iostream>
using namespace std;

// définition d'une variable globale
int Var1 = 1;

// définition d'un espace de noms
namespace Espace1 {
    // définition de deux variables dans l'espace de noms
    int Var1 = 2;
    int Var2;
}

int main(){
    // Définition d'une variable dans le main()
    int Var2 = 4;
    
    // affectation de valeur à la variable V2 de l'espace de nom
    Espace1::Var2 = 3;
    
    cout << "Var1 Globale : " << Var1 << endl;
    cout << "Var1 de l'espace de noms : " << Espace1::Var1 << endl;
    
    cout<<"Var2 de l'espace de noms : " << Espace1::Var2 << endl;
    cout<<"Var2 du main() : " << Var2 << endl;
    
    return 0;
}
```

### Exemple espace de noms 2

```
#include <iostream>
using namespace std;

namespace Espace1 {
    int Var = 10;
    
    void F_Espace () {
        cout<<"Fonction de l'Espace1" << endl;
    }
}

namespace Espace2 {
    int Var = 20;
    
    void F_Espace () {
        cout<<"Fonction de l'Espace2" << endl;
    }
}

int main(){
    cout << "Var de l'Espace1 : " << Espace1::Var << endl;
    Espace1::F_Espace();
    cout << endl;
    
    cout << "Var de l'Espace2 : " << Espace2::Var << endl;
    Espace2::F_Espace();
    cout << endl;
    
    return 0;
}
```

