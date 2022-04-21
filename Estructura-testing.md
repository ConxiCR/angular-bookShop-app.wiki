## structure

 imports {}
 
 describe('',()=> {

     beforeEach(() => {

        TestBed.configureTestingModule({
            imports: [
                HttpClientTestingModule//no es una petición real
            ],
            declarations: [
                component???
            ],
            providers: [
                service???
            ],
            schemas: [CUSTOM_ELEMENTS_SCHEMA, NO_ERRORS_SCHEMA]
        });
    });

    beforeEach(() => {

        fixture = TestBed.createComponent(CartComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();//component ngOnit
        service = fixture.debugElement.injector.get(BookService);
    });

    it('should create', () => {
        
        expect(component).toBeTruthy();
    });

    //test method with return
    it('getTotalPrice returns and amount', () => {
        const totalPrice = component.getTotalPrice(listBook);

        expect(totalPrice).toBeGreaterThan(0);
        //no va a ser 0
        expect(totalPrice).not.toBe(0);
        //no va a ser nulo. Con el not delante se hace la negación del método
        expect(totalPrice).not.toBeNull();
    });

    it('onInputNumberChange decrements correctly', () => {
        
        const action = 'minus';
        const book = {
            name: '',
            author: '',
            isbn: '',
            price: 15,
            amount: 3
        };

        //llamada a un servicio con spy
        const spy1 = spyOn(service, 'updateAmountBook').and.callFake(() => null);//se hace una llamada falsa. no llama al servicio real. El servicio esta fuera. Cuando el servicio se llama dentro del componente no se puede aplicar el `callFake`
        const spy2 = spyOn(component, 'getTotalPrice').and.callFake(() => null);
        
        >testeamos si realmente decrementa
        expect(book.amount).toBe(3);

        component.onInputNumberChange(action, book);

        //testeamos si realmente decrementa
        expect(book.amount).toBe(2);

        expect(spy1).toHaveBeenCalled();
        expect(spy2).toHaveBeenCalled();

    });
 })

Los spy's se tienen que llamar antes de los  métodos.

>se llama un espia del método y se cambia por otro método
    const spy1 = spyOn(service, 'updateAmountBook').and.callFake(() => null);

>llamamos al spy para acceder a un método  privado. Se declara antes del método. El método se va a espiar y a llamar.
        const spy1 = spyOn((component as any), '_clearListCartBook').and.callThrough();