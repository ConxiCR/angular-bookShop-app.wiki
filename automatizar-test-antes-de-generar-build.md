En el `package.json` creamos un `script` para que:

  1. pase todos los test.
  2. Si pasa todos los test, haga el build.

    "testbuild": "ng test --no-watch && ng build",

Creará la carpeta dist si todo es correcto.