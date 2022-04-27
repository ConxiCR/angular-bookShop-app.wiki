### ruta en navegador ###

Botón derecho o F12

    source>context>webpack>.>src>app>page>home>home.component.spec.ts

Ponemos un breakpoint en el test a donde esta el error. En consola ponemos el componente que estanos buscando y nos dará la composición del objeto.

### Otra forma es poner `debugger` en el código ###

        debugger;
        component.getBooks();//si getBooks trae un array vacio

        expect(component.listBook.length).toBe(3);