***Creación mock y composición***

    beforeEach(() => {
        TestBed.configureTestingModule({
            imports: [
                HttpClientTestingModule//no es una petición real
            ],
            declarations: [
                CartComponent
            ],
            providers: [
                BookService,
                //CartComponent
                {
                   provide: MatDialog,  useValue: {}
                }
            ],
            schemas: [CUSTOM_ELEMENTS_SCHEMA, NO_ERRORS_SCHEMA]
        });
    });

>provide: MatDialog,  useValue: {} 

>creamos un mock del servicio. Le decimos que MatDialog original que es un objeto vacío. Creamos una constante para redirigir el MatDialog que pasa a ser MatDialogMock.

>provide: MatDialog,  useValue: MatDialogMock


Siguiente error:
![image](https://user-images.githubusercontent.com/67627523/165461196-2ece4f5a-19dc-4efd-a807-e5b2bc069ae3.png)



 