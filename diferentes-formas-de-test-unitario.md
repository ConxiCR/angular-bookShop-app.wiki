### Modelo explicado en los tests unitarios p.e. service ###

### Otro modelo ###
***Estructura***

            it('should create', inject([CartComponent], (testComponent: CartComponent) => {
              expect(testComponent).toBeTruthy()
            }));

Pasamos un `inject`. Pasándole una [] con los componentes que se quieren inyectar (puede ser uno o varios). Después del [] pasamos la variable que vamos a recibir (el componente que se esta inyectando o componentes). Al final llamamos a la función que va a hacer el test con un `expect`. Para instanciar los componentes se tienen que poner en los `providers` en lugar de `declarations` como se estaba utilizando en el otro sistema de testear.

          beforeEach(() => {
            TestBed.configureTestingModule({
               imports: [
                HttpClientTestingModule//no es una petición real
              ],
               declarations: [
                //CartComponent
              ],
               providers: [
                BookService,
                CartComponent
              ],
            schemas: [CUSTOM_ELEMENTS_SCHEMA, NO_ERRORS_SCHEMA]
          });
         });