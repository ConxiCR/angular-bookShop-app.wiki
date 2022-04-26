En principio, la navegación del proyecto se realiza desde el .html. Hay diferentes navegaciones (home, carrito, BookShop).

Haremos un cambio para que la navegación sea des del `componente en type` y así poder hacer los `tests`.

1º Creamos un método para navegar en .ts.

2º Modificamos el método del .ts en el componente .html. Modificamos el .css para que salga el cursor de la mano.

       <a class="nav-link" [routerLink]="['/home']">Home</a>
       Cambiar por:
       <a class="nav-link" (click)="navTo('home')">Home</a>

3º Creamos el fichero de test. Configuramos los beforeEach().









