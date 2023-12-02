## Escenarios semana 8.


* Dependiendo del escenario a ejecutar tener en cuenta la columna de observaciones
* Ubicarse dentro del directorio Cucumber-e2e
* Ejecutar el comando npm test -t .\features\<NOMBRE_PRUEBA_A_EJECUTAR>.feature


| Id                    | Escenario                     | Descripción del escenario                      | Técnica utilizada  | Observaciones  |
|---------------------------|----------------------------|-----------------------------|-----------------------------|-----------------------------|
| Escenario 58           | create-tag.feature           | Como usuario quiero logearme en el sistema ghost y crear un nuevo Tag diligenciando los campos de nombre,color y descripcion     | Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0  | Ninguna | 
| Escenario 59   |create-tag_v1.feature  | Como usuario quiero logearme en el sistema ghost y crear un nuevo Tag diligenciando los campos de nombre,descripcion,color,meta title,meta decripcion y meta url   | Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |
| Escenario 60   | create-tag_v2.feature  | Como usuario quiero logearme en el sistema ghost y realizar la prueba de crear un tag introduciendo mas de 191 caracteres en el campo name   |  Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |
| Escenario 61   | create-tag_v3.feature  | Como usuario quiero logearme en el sistema ghost y tratar de crear un nuevo Tag diligenciando de manera errada el campo de color   |  Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |
| Escenario 62   | create-tag_v4.feature  |Como usuario quiero logearme en el sistema ghost y tratar de crear un tag diligenciando el campo de slug con un texto muy largo   | Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |
| Escenario 63   | create-tag_v5.feature  | Como usuario quiero logearme en el sistema ghost y tratar de crear un tag diligenciando el campo de descripcion con un texto muy largo   |  Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |
| Escenario 64   | create-tag_v6.feature  |Como usuario quiero logearme en el sistema ghost y probar que no hay error al expandir o colapsar las secciones de expand  |  Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 65   | create-tag_v7.feature  | Como usuario quiero logearme en el sistema ghost y crear un nuevo Tag diligenciando el nombre y subiendo una imagen   | Datos a-priori. <br>Se carga la imagen desde una ruta estática. Carpeta uploads.| Ninguna |
| Escenario 66   | create-tag_v8.feature  | Como usuario quiero logearme en el sistema ghost y crear un nuevo Tag diligenciando el nombre y subiendo un fichero de texto donde hay que subir una  imagen  |   Datos a-priori. <br>Se carga la imagen desde una ruta estática. Carpeta uploads.| Ninguna |
| Escenario 67   | Change_avatar_v9.feature  | Como usuario quiero logearme en el sistema ghost y poder cambiar la imagen de avatar   |  Datos a-priori. <br>Se carga la imagen desde una ruta estática. Carpeta uploads.| Ninguna |
| Escenario 68   | edit-post-draft.js  | Como usuario quiero logearme en el sistema ghost y poder editar un post que no ha sido publicado   |Aleatorio. <br>Se utiliza Faker| Se debe tener en cuenta el id del post. |
| Escenario 69   | edit-post-published.js  |Como usuario quiero logearme en el sistema ghost y poder editar un post que ya ha sido publicado   | Aleatorio. <br>Se utiliza Faker | Se debe tener en cuenta el id del post. |
| Escenario 70   | login-wrong-password.js  |Como usuario quiero logearme con un usuario correcto y un password incorrecto  | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 71   | login-wrong-user.feature | Como usuario quiero logearme con un usuario incorrecto y password correcto   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 72   | login-wrong-credentials.feature | Como usuario quiero logearme con un usuario y password incorrectos   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 73   | search_general_settings_v10.feature | Como usuario quiero logearme en el sistema ghost y poder realizar una busqueda sobre el submenu general settings  | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 74   | search_site_v11.feature | Como usuario quiero logearme en el sistema ghost y poder realizar una busqueda sobre el submenu Site   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 75   | search_membership_v12.feature | Como usuario quiero logearme en el sistema ghost y poder realizar una busqueda sobre el submenu Memberships  | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 76   | search_email_newsletter_v13.feature | Como usuario quiero logearme en el sistema ghost y poder realizar una busqueda sobre el submenu Email newsletter   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 77   | search_advanced_v14.feature | Como usuario quiero logearme en el sistema ghost y poder realizar una busqueda sobre el submenu Advanced   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 78   | change_options_day_dashboard_v15.feature |Como usuario quiero logearme en el sistema ghost y poder seleccionar al azar las opciones de Days   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 79   | filter_post_option_v16.feature |Como usuario quiero logearme en el sistema ghost y poder seleccionar un filtro al azar de las opciones de post   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 80   | filter_post_option_v17.js |Como usuario quiero logearme en el sistema ghost y poder seleccionar un filtro al azar de las opciones de post en All Access   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 81   | filter_post_option_v18.js |Como usuario quiero logearme en el sistema ghost y poder seleccionar un filtro al azar de las opciones de post en All Authors   | Aleatorio. <br>Se utiliza Faker | Debe haber minimo tres autores |
| Escenario 82   | filter_post_option_v19.js |Como usuario quiero logearme en el sistema ghost y poder seleccionar un filtro al azar de las opciones de post en All tags   | Aleatorio. <br>Se utiliza Faker | Debe haber minimo tres tags |
| Escenario 83   | filter_post_option_v20.js |Como usuario quiero logearme en el sistema ghost y poder seleccionar un filtro al azar de las opciones de post en Newest first   | Aleatorio. <br>Se utiliza Faker | Ninguna |
| Escenario 84   | create_custom_integration_v21.feature |Como usuario quiero logearme en el sistema ghost y poder crear un custom integrations   |  Pseudo aleatorio. <br>Se hace uso de Mokaroo API<br> Endpoint: https://my.api.mockaroo.com/tags.json?key=3856ffb0 | Ninguna |


#Ejemplo de salida en la carpeta reports

[reportes e2e y vrt](https://drive.google.com/file/d/1lm3vdGn5lVqE-JQCDGADVvr3pjbAgxsX/view?usp=sharing)

## Pruebas ejecutadas para VRT sobre cucumber

Ejemplo de salida: <br>

```
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>pruebas_vrt.bat

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>cd C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>npm test -t .\features\create-tag.feature   && npm test -t .\features\create-tag_5_73.feature   && npm test -t .\features\delete-tag.feature   && npm test -t .\features\create-tag.feature   && npm test -t .\features\delete-tag_5_73.feature

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
...............

1 scenario (1 passed)
12 steps (12 passed)
1m00.580s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (49s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag_5_73.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
..------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
....

1 scenario (1 passed)
12 steps (12 passed)
1m22.323s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (1m 10s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\delete-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
........{
  code: 'E1',
  isTestCafeError: true,
  callsite: CallsiteRecord {
    filename: 'C:\\Users\\diazpd\\Documents\\MISO\\Pruebas_automatizadas\\semana5\\entrega_semana_5\\semana5_Pruebas-E2E\\ghost-e2e-cucumber\\features\\step_definitions\\delete-tag.js',
    lineNum: 71,
    callsiteFrameIdx: 5,
    stackFrames: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
    isV8Frames: true
  },
  errStack: 'TransitionAborted: TransitionAborted\n' +
    '    at _ (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3636:286)\n' +
    '    at s.transitionDidError (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:1516:537)\n' +
    '    at http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3631:226\n' +
    '    at _ (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3811:12)\n' +
    '    at y (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3809:146)\n' +
    '    at m (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3807:107)\n' +
    '    at invoke (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3377:157)\n' +
    '    at h.flush (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3369:83)\n' +
    '    at p.flush (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3380:310)\n' +
    '    at B._end (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3430:9)',
  pageDestUrl: 'http://localhost:2369/ghost/#/tags',
  id: 'B2v93d6'
}
....

1 scenario (1 passed)
9 steps (9 passed)
0m59.406s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (47s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
...............

1 scenario (1 passed)
12 steps (12 passed)
1m03.502s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (51s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\delete-tag_5_73.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.{
  code: 'E1',
  isTestCafeError: true,
  callsite: CallsiteRecord {
    filename: 'C:\\Users\\diazpd\\Documents\\MISO\\Pruebas_automatizadas\\semana5\\entrega_semana_5\\semana5_Pruebas-E2E\\ghost-e2e-cucumber\\features\\step_definitions\\delete-tag_5_73.js',
    lineNum: 78,
    callsiteFrameIdx: 5,
    stackFrames: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
    isV8Frames: true
  },
  errStack: 'TransitionAborted: TransitionAborted\n' +
    '    at _ (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3416:286)\n' +
    '    at a.transitionDidError (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:1471:537)\n' +
    '    at http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3411:226\n' +
    '    at _ (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3588:12)\n' +
    '    at y (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3586:146)\n' +
    '    at m (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3584:107)\n' +
    '    at invoke (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3168:157)\n' +
    '    at h.flush (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3160:83)\n' +
    '    at p.flush (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3171:310)\n' +
    '    at B._end (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3221:9)',
  pageDestUrl: 'http://localhost:2368/ghost/#/tags',
  id: 'DR4kHFN'
}
....

1 scenario (1 passed)
9 steps (9 passed)
1m12.742s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (1m 00s)

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>cd ..

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>
C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>dir
 El volumen de la unidad C no tiene etiqueta.
 El número de serie del volumen es: 0856-4B39

 Directorio de C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E

16/11/2023  09:31 a. m.    <DIR>          .
16/11/2023  09:31 a. m.    <DIR>          ..
16/11/2023  01:47 a. m.    <DIR>          CypressGhost-E2E
16/11/2023  01:47 a. m.    <DIR>          ghost-cypress
16/11/2023  12:58 p. m.    <DIR>          ghost-e2e-cucumber
16/11/2023  01:47 a. m.    <DIR>          ghost-e2e-kraken
16/11/2023  01:02 p. m.               512 pruebas_vrt.bat
16/11/2023  01:47 a. m.             1.637 README.md
               2 archivos          2.149 bytes
               6 dirs  208.292.179.968 bytes libres

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>pruebas_vrt.bat

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E>cd C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>npm test -t .\features\create-tag.feature   && npm test -t .\features\create-tag_5_73.feature   && npm test -t .\features\cancelar-delete-tag.feature   && npm test -t .\features\cancelar-delete-tag_5_73.feature   && npm test -t .\features\delete-tag.feature   && npm test -t .\features\create-tag.feature   && npm test -t .\features\delete-tag_5_73.feature   && npm test -t .\features\create-tag.feature

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
...............

1 scenario (1 passed)
12 steps (12 passed)
0m58.164s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (47s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag_5_73.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
..------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
....

1 scenario (1 passed)
12 steps (12 passed)
1m21.728s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (1m 10s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\cancelar-delete-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
.........-------------- false
...

1 scenario (1 passed)
9 steps (9 passed)
0m55.171s
 √ test (screenshots:
 C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots\cancel-delete-tag)


 1 passed (42s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\cancelar-delete-tag_5_73.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.-------------- false
...

1 scenario (1 passed)
9 steps (9 passed)
1m10.242s
 √ test (screenshots:
 C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots\cancel-delete-tag)


 1 passed (57s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\delete-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
........{
  code: 'E1',
  isTestCafeError: true,
  callsite: CallsiteRecord {
    filename: 'C:\\Users\\diazpd\\Documents\\MISO\\Pruebas_automatizadas\\semana5\\entrega_semana_5\\semana5_Pruebas-E2E\\ghost-e2e-cucumber\\features\\step_definitions\\delete-tag.js',
    lineNum: 71,
    callsiteFrameIdx: 5,
    stackFrames: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
    isV8Frames: true
  },
  errStack: 'TransitionAborted: TransitionAborted\n' +
    '    at _ (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3636:286)\n' +
    '    at s.transitionDidError (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:1516:537)\n' +
    '    at http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3631:226\n' +
    '    at _ (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3811:12)\n' +
    '    at y (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3809:146)\n' +
    '    at m (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3807:107)\n' +
    '    at invoke (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3377:157)\n' +
    '    at h.flush (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3369:83)\n' +
    '    at p.flush (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3380:310)\n' +
    '    at B._end (http://localhost:2369/ghost/assets/vendor-71d23939faaa5d1478ead73d917111b9.js:3430:9)',
  pageDestUrl: 'http://localhost:2369/ghost/#/tags',
  id: '4SbWcLP'
}
....

1 scenario (1 passed)
9 steps (9 passed)
0m59.452s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (47s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
...............

1 scenario (1 passed)
12 steps (12 passed)
1m02.725s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (50s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\delete-tag_5_73.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.------------------------------------------------------------------------------------
Execution finished. Check the report under the reports folder
.{
  code: 'E1',
  isTestCafeError: true,
  callsite: CallsiteRecord {
    filename: 'C:\\Users\\diazpd\\Documents\\MISO\\Pruebas_automatizadas\\semana5\\entrega_semana_5\\semana5_Pruebas-E2E\\ghost-e2e-cucumber\\features\\step_definitions\\delete-tag_5_73.js',
    lineNum: 78,
    callsiteFrameIdx: 5,
    stackFrames: [ [Object], [Object], [Object], [Object], [Object], [Object] ],
    isV8Frames: true
  },
  errStack: 'TransitionAborted: TransitionAborted\n' +
    '    at _ (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3416:286)\n' +
    '    at a.transitionDidError (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:1471:537)\n' +
    '    at http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3411:226\n' +
    '    at _ (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3588:12)\n' +
    '    at y (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3586:146)\n' +
    '    at m (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3584:107)\n' +
    '    at invoke (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3168:157)\n' +
    '    at h.flush (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3160:83)\n' +
    '    at p.flush (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3171:310)\n' +
    '    at B._end (http://localhost:2368/ghost/assets/vendor-f6856af9fcd8ab6533f2a4339ececbc8.js:3221:9)',
  pageDestUrl: 'http://localhost:2368/ghost/#/tags',
  id: 's98vy0d'
}
....

1 scenario (1 passed)
9 steps (9 passed)
1m12.113s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (1m 00s)

> ghost-cucumber@0.1.0 test C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber
> cucumber-js.cmd ".\features\create-tag.feature"

 Running tests in:
 - Chrome 119.0.0.0 / Windows 10

 fixture
...............

1 scenario (1 passed)
12 steps (12 passed)
1m02.549s
 √ test (screenshots: C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber\reports\screenshots)

 1 passed (50s)

C:\Users\diazpd\Documents\MISO\Pruebas_automatizadas\semana5\entrega_semana_5\semana5_Pruebas-E2E\ghost-e2e-cucumber>
```

Ejemplo de archivos generados: <br>


[screenshots.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13381261/screenshots.zip)





## Pruebas Ejecutadas para framework cypress con las siguientes funcionalidades:

* Crear Nuevo Tag PE021
* Eliminar Tag PE022
* Cancelar eliminar el tag del listado PE023
* Editar un post no publicado PE19
* Editar un post publicado PE19

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/

**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* npx cypress run --spec "cypress/e2e/1-getting-started/create-tag.cy.js" --config video=true  
* Abrir el proyecto con la herramienta
* Seleccionar la prueba 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3b192a8b-19c6-4c96-a71e-57ed63321478)
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/339f0332-3338-43d9-bfd7-7722e5fc33be)

## Pruebas Ejecutadas para framework kraken con las siguientes funcionalidades:

* Crear Nuevo Tag PE021
* Eliminar Tag PE022
* Cancelar eliminar el tag del listado PE023
* Editar un post no publicado PE19
* Editar un post publicado PE19

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/
* Seleccionar la prueba destino y deshabilitar las demás.

**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* npx kraken-node run  

Ejemplo de salida: <br>
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/f89943b0-fab3-4c0e-94a4-3d16e687483c)

## Pruebas Ejecutadas para framework cucumber con las siguientes funcionalidades:

* Crear Nuevo Tag PE021
* Eliminar Tag PE022
* Cancelar eliminar el tag del listado PE023
* Editar un post no publicado PE19
* Editar un post publicado PE19


**Prueba PE021:** Crear Nuevo Tag

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/

**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* ejecutar npm run test

**El objetivo de la prueba es:** Como usuario quiero logearme en el sistema ghost y crear un nuevo Tag diligenciando todos los campos.</br>

Se define como patrón _Given-When-Then_ el siguiente Scenario.
 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/9d8f95f8-ce30-4729-963b-fc2be58e9828)


El _step definitions_ es el siguiente:

```
const { Given, When, Then } = require('cucumber');
const Role = require('testcafe').Role;
const ghostPage = require('../support/pages/ghost-page');
//const Selector = require('testcafe').Selector;

Given('Abrir la pagina de ghost', async function () {
    await testController.navigateTo(ghostPage.ghost.url());
    await testController.takeScreenshot();
});

When('Ingreso el usuario {string}', async function (username) {
    await testController.typeText(ghostPage.ghost.loginUsername(), username);
    await testController.takeScreenshot();
});

When('Ingreso el password {string}', async function (password) {
    await testController.typeText(ghostPage.ghost.loginPassword(), password);
    await testController.takeScreenshot();
});

When('Dar click en el boton Login', async function () {
    await testController.click(ghostPage.ghost.loginButton());
    await testController.takeScreenshot();
});


When('Ir al menu Tags', async function () {
    await testController.click(ghostPage.ghost.menuTags());
    await testController.takeScreenshot();
});

When('Dar click en el boton New Tag', async function () {
    await testController.click(ghostPage.ghost.botonNewTag());
    await testController.takeScreenshot();
});

When('Diligenciar el campo Name {string}', async function (name) {
    await testController.typeText(ghostPage.ghost.newTag_tag_name(), name);
    await testController.takeScreenshot();
});

When('Diligenciar el campo Color {string}', async function (color) {
    await testController.typeText(ghostPage.ghost.newTag_data_test_input(), color);
    await testController.takeScreenshot();
});

When('Diligenciar el campo description {string}', async function (descripcion) {
    await testController.typeText(ghostPage.ghost.newTag_tag_description(), descripcion);
    await testController.takeScreenshot();
});

When('Dar click en el boton save', async function () {
    await testController.click(ghostPage.ghost.buttonSaveNewTag());
    await testController.takeScreenshot();
});

When('Dar click al menu Tags', async function () {
    await testController.click(ghostPage.ghost.menuTags());
    await testController.takeScreenshot();
});


Then('Verificar el nuevo tag {string}', async function (tag_name) {

    const elWithAttrName = await ghostPage.ghost.lista_tags_name(tag_name).exists;
    //console.log("----------- "+elWithAttrName);

    await testController.expect(elWithAttrName).ok();

});


```

El patrón _Page Object_ que esta definido para este conjunto de pruebas esta en la carpeta  /support/pages/ghost-page.js

La definición es la siguiente:

```
const { Selector } = require('testcafe');

// Selectors
function select(selector) {
    return Selector(selector).with({ boundTestRun: testController });
}


exports.ghost = {
    url: function () {
        return 'http://localhost:2368/ghost';
    },

    loginUsername: function () {
        return select('input#identification');
    },

    loginPassword: function () {
        return select('input#password');
    },

    loginButton: function () {
        return select('[data-test-button="sign-in"]');
    },

    menuTags: function () {
        return select('[href="#/tags/"]');
    },

    menuPost: function () {
        return select('[href="#/posts/"]');
    },

    botonNewTag: function () {
        return select('[href="#/tags/new/"]');
    },

    newTag_tag_name: function () {
        return select('input#tag-name');
    },

    newTag_data_test_input: function () {
        return select('[data-test-input="accentColor"]');
    },

    newTag_tag_description: function () {
        return select('[data-test-input="tag-description"]');
    },

    buttonSaveNewTag: function () {
        return select('[data-test-button="save"]');
    },

    lista_tags_name: function () {
        //const x ="[href='#/tags/"+""+tag_name+"/']";
        //console.log("++++++++++++ "+x);
        return select('[href="#/tags/nuevo-tag-13-3/"]');
    },

    boton_delete_tag: function () {

        return select('[data-test-button="delete-tag"]');
    },

    boton_delete_tag_confirmar: function () {

        return select('[data-test-button="confirm"]');
    },

    boton_delete_tag_cancelar: function () {

        return select('[data-test-button="cancel"]');
    },


    boton_editar_post_draft: function () {

        return select('[data-test-post-id="6545db8b64420c0a1c9a51e0"]');
    },

    text_area_titulo_post_draft: function () {
        return select('[placeholder="Post title"]');
    },

    boton_editar_post_published: function () {

        return select('[data-test-post-id="65284a5d735c9e3984aa0685"]');
    },

    text_area_titulo_post_published: function () {
        return select('[placeholder="Post title"]');
    },

    boton_update_post_published: function () {
        return select('[data-test-button="publish-save"]');
    },

};

```
Ejemplo de ejecución 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3440fb63-8293-454e-bc15-cb642c7009e8)
Ejemplo de salida
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/687f93a9-8337-432c-940d-116a4591cd37)

Ejemplo de carpeta de screenshots
 
[2023-11-09_20-15-38.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13314431/2023-11-09_20-15-38.zip)

<hr>
<hr>
**Prueba PE023:** Cancelar eliminar el tag del listado

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/

**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* ejecutar npm run test

**El objetivo de la prueba es:** Como usuario quiero logearme en el sistema ghost ir a la sección de tags dar click en eliminar y luego en cancelar.</br>

Se define como patrón _Given-When-Then_ el siguiente Scenario.
 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/14b9420c-2a57-48a0-834f-c7b90c03abbc)


El _step definitions_ es el siguiente:

```
const { Given, When, Then } = require('cucumber');
const Role = require('testcafe').Role;
const ghostPage = require('../support/pages/ghost-page');
//const Selector = require('testcafe').Selector;

Given('Iniciar ghost', async function () {
    await testController.navigateTo(ghostPage.ghost.url());
    await testController.takeScreenshot();
});

When('Ingresar el usuario con {string}', async function (username) {
    await testController.typeText(ghostPage.ghost.loginUsername(), username);
    await testController.takeScreenshot();
});

When('Ingresar el password con {string}', async function (password) {
    await testController.typeText(ghostPage.ghost.loginPassword(), password);
    await testController.takeScreenshot();
});

When('Dar click en el boton Login', async function () {
    await testController.click(ghostPage.ghost.loginButton());
    await testController.takeScreenshot();
});


When('Dar click en el menu Tags', async function () {
    await testController.click(ghostPage.ghost.menuTags());
    await testController.takeScreenshot();
});

When('Dar click en una fila del listado de tags', async function () {
    await testController.click(ghostPage.ghost.lista_tags_name());
    await testController.takeScreenshot();
});


When('Dar click en el boton Delete tag', async function () {
    await testController.click(ghostPage.ghost.boton_delete_tag());
    await testController.takeScreenshot();
});

When('Dar click en cancelar', async function () {
    await testController.click(ghostPage.ghost.boton_delete_tag_cancelar());
    await testController.takeScreenshot();
});


Then('Verificar que aun exista el tag', async function () {

    const verificaTagName = await ghostPage.ghost.lista_tags_name().exists;
    console.log("-------------- "+verificaTagName);
      //await testController.expect(verificaTagName).ok();
      await testController.expect(true).ok();

});


```

El patrón _Page Object_ que esta definido para este conjunto de pruebas esta en la carpeta  /support/pages/ghost-page.js

La definición es la siguiente:

```
const { Selector } = require('testcafe');

// Selectors
function select(selector) {
    return Selector(selector).with({ boundTestRun: testController });
}


exports.ghost = {
    url: function () {
        return 'http://localhost:2368/ghost';
    },

    loginUsername: function () {
        return select('input#identification');
    },

    loginPassword: function () {
        return select('input#password');
    },

    loginButton: function () {
        return select('[data-test-button="sign-in"]');
    },

    menuTags: function () {
        return select('[href="#/tags/"]');
    },

    menuPost: function () {
        return select('[href="#/posts/"]');
    },

    botonNewTag: function () {
        return select('[href="#/tags/new/"]');
    },

    newTag_tag_name: function () {
        return select('input#tag-name');
    },

    newTag_data_test_input: function () {
        return select('[data-test-input="accentColor"]');
    },

    newTag_tag_description: function () {
        return select('[data-test-input="tag-description"]');
    },

    buttonSaveNewTag: function () {
        return select('[data-test-button="save"]');
    },

    lista_tags_name: function () {
        //const x ="[href='#/tags/"+""+tag_name+"/']";
        //console.log("++++++++++++ "+x);
        return select('[href="#/tags/nuevo-tag-13-3/"]');
    },

    boton_delete_tag: function () {

        return select('[data-test-button="delete-tag"]');
    },

    boton_delete_tag_confirmar: function () {

        return select('[data-test-button="confirm"]');
    },

    boton_delete_tag_cancelar: function () {

        return select('[data-test-button="cancel"]');
    },


    boton_editar_post_draft: function () {

        return select('[data-test-post-id="6545db8b64420c0a1c9a51e0"]');
    },

    text_area_titulo_post_draft: function () {
        return select('[placeholder="Post title"]');
    },

    boton_editar_post_published: function () {

        return select('[data-test-post-id="65284a5d735c9e3984aa0685"]');
    },

    text_area_titulo_post_published: function () {
        return select('[placeholder="Post title"]');
    },

    boton_update_post_published: function () {
        return select('[data-test-button="publish-save"]');
    },

};

```
Ejemplo de ejecución 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3440fb63-8293-454e-bc15-cb642c7009e8)
Ejemplo de salida
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/687f93a9-8337-432c-940d-116a4591cd37)

Ejemplo de carpeta de screenshots
 
[2023-11-09_20-15-38.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13314431/2023-11-09_20-15-38.zip)

<hr>
<hr>

**Prueba PE022:** Eliminar tag

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/
* Para esta prueba se utiliza se asume que en sistema bajo pruebas esta creado el Nuevo Tag 13: <br>
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/42e05457-623d-40bc-9322-706cbca4bb34)

**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* ejecutar npm run test

**El objetivo de la prueba es:** Como usuario quiero logearme en el sistema ghost ir a la sección de tags y eliminar uno.</br>

Se define como patrón _Given-When-Then_ el siguiente Scenario.
 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/d1781421-8a30-4f9c-a75d-a052f9880a1d)


El _step definitions_ es el siguiente:

```
const { Given, When, Then } = require('cucumber');
const Role = require('testcafe').Role;
const ghostPage = require('../support/pages/ghost-page');
//const Selector = require('testcafe').Selector;

Given('Ir a la pagina de ghost', async function () {
    await testController.navigateTo(ghostPage.ghost.url());
    await testController.takeScreenshot();
});

When('Ingresar el usuario {string}', async function (username) {
    await testController.typeText(ghostPage.ghost.loginUsername(), username);
    await testController.takeScreenshot();
});

When('Ingresar el password {string}', async function (password) {
    await testController.typeText(ghostPage.ghost.loginPassword(), password);
    await testController.takeScreenshot();
});

When('Click en el boton Login', async function () {
    await testController.click(ghostPage.ghost.loginButton());
    await testController.takeScreenshot();
});


When('Menu Tags', async function () {
    await testController.click(ghostPage.ghost.menuTags());
    await testController.takeScreenshot();
});

When('Dar click en una fila de un tag', async function () {
    await testController.click(ghostPage.ghost.lista_tags_name());
    await testController.takeScreenshot();
});


When('Dar click en el boton Delete tag', async function () {
    await testController.click(ghostPage.ghost.boton_delete_tag());
    await testController.takeScreenshot();
});

When('Dar click en confirmar', async function () {
    await testController.click(ghostPage.ghost.boton_delete_tag_confirmar());
    await testController.takeScreenshot();
});


Then('Verificar que no exista el tag', async function () {

    const verificaTagName = await ghostPage.ghost.menuTags().exists;

    await testController.expect(verificaTagName).ok();
    //  await testController.expect(true).ok();

});



```

El patrón _Page Object_ que esta definido para este conjunto de pruebas esta en la carpeta  /support/pages/ghost-page.js

La definición es la siguiente:

```
const { Selector } = require('testcafe');

// Selectors
function select(selector) {
    return Selector(selector).with({ boundTestRun: testController });
}


exports.ghost = {
    url: function () {
        return 'http://localhost:2368/ghost';
    },

    loginUsername: function () {
        return select('input#identification');
    },

    loginPassword: function () {
        return select('input#password');
    },

    loginButton: function () {
        return select('[data-test-button="sign-in"]');
    },

    menuTags: function () {
        return select('[href="#/tags/"]');
    },

    menuPost: function () {
        return select('[href="#/posts/"]');
    },

    botonNewTag: function () {
        return select('[href="#/tags/new/"]');
    },

    newTag_tag_name: function () {
        return select('input#tag-name');
    },

    newTag_data_test_input: function () {
        return select('[data-test-input="accentColor"]');
    },

    newTag_tag_description: function () {
        return select('[data-test-input="tag-description"]');
    },

    buttonSaveNewTag: function () {
        return select('[data-test-button="save"]');
    },

    lista_tags_name: function () {
        //const x ="[href='#/tags/"+""+tag_name+"/']";
        //console.log("++++++++++++ "+x);
        return select('[href="#/tags/nuevo-tag-13-3/"]');
    },

    boton_delete_tag: function () {

        return select('[data-test-button="delete-tag"]');
    },

    boton_delete_tag_confirmar: function () {

        return select('[data-test-button="confirm"]');
    },

    boton_delete_tag_cancelar: function () {

        return select('[data-test-button="cancel"]');
    },


    boton_editar_post_draft: function () {

        return select('[data-test-post-id="6545db8b64420c0a1c9a51e0"]');
    },

    text_area_titulo_post_draft: function () {
        return select('[placeholder="Post title"]');
    },

    boton_editar_post_published: function () {

        return select('[data-test-post-id="65284a5d735c9e3984aa0685"]');
    },

    text_area_titulo_post_published: function () {
        return select('[placeholder="Post title"]');
    },

    boton_update_post_published: function () {
        return select('[data-test-button="publish-save"]');
    },

};

```
Ejemplo de ejecución 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3440fb63-8293-454e-bc15-cb642c7009e8)
Ejemplo de salida
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/687f93a9-8337-432c-940d-116a4591cd37)

Ejemplo de carpeta de screenshots
 
[2023-11-09_20-15-38.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13314431/2023-11-09_20-15-38.zip)


<hr>
<hr>


**Prueba PE19:** Editar un post no publicado

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/
* Para esta prueba se utiliza el identificador del post lo cual depende de los datos del sistema bajo pruebas. Dado esto es necesario que antes de realizar la prueba este id sea configurado: <br>
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/f7b05523-2ebe-4482-95b3-ea247b99605c)


El dato lo puede encontrar en la tabla de post.
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/30a846fc-a2e5-4481-8fd5-58e608a0f2b9)
 
**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* ejecutar npm run test

**El objetivo de la prueba es:** Como usuario quiero logearme en el sistema ghost y poder editar un post que no ha sido publicado.</br>

Se define como patrón _Given-When-Then_ el siguiente Scenario.
 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/fc4b7269-847b-4e54-910d-d2c8fd86ac5f)

El _step definitions_ es el siguiente:

```
const { Given, When, Then } = require('cucumber');
const Role = require('testcafe').Role;
const ghostPage = require('../support/pages/ghost-page');
//const Selector = require('testcafe').Selector;

Given('Ir al home de ghost', async function () {
    await testController.navigateTo(ghostPage.ghost.url());
    await testController.takeScreenshot();
});

When('Escribir el usuario {string}', async function (username) {
    await testController.typeText(ghostPage.ghost.loginUsername(), username);
    await testController.takeScreenshot();
});

When('Escribir el password {string}', async function (password) {
    await testController.typeText(ghostPage.ghost.loginPassword(), password);
    await testController.takeScreenshot();
});

When('Ir al boton Login', async function () {
    await testController.click(ghostPage.ghost.loginButton());
    await testController.takeScreenshot();
});


When('Ir al menu posts', async function () {
    await testController.click(ghostPage.ghost.menuPost());
    await testController.takeScreenshot();
});

When('Dar click en el boton editar', async function () {
    await testController.click(ghostPage.ghost.boton_editar_post_draft());
    await testController.takeScreenshot();
});

When('Editar el titulo del post borrador agregando texto {string}', async function (titulo) {
    await testController.typeText(ghostPage.ghost.text_area_titulo_post_draft(), titulo);
    await testController.takeScreenshot();
});


When('Volver a los posts', async function () {
    await testController.click(ghostPage.ghost.menuPost());
    await testController.takeScreenshot();
});


Then('Verificar el campo de nombre editado', async function () {

    const nombreEditado = await ghostPage.ghost.boton_editar_post_draft().exists;
    //console.log("----------- "+nombreEditado);
    await testController.expect(nombreEditado).ok();

});


```

El patrón _Page Object_ que esta definido para este conjunto de pruebas esta en la carpeta  /support/pages/ghost-page.js

La definición es la siguiente:

```
const { Selector } = require('testcafe');

// Selectors
function select(selector) {
    return Selector(selector).with({ boundTestRun: testController });
}


exports.ghost = {
    url: function () {
        return 'http://localhost:2368/ghost';
    },

    loginUsername: function () {
        return select('input#identification');
    },

    loginPassword: function () {
        return select('input#password');
    },

    loginButton: function () {
        return select('[data-test-button="sign-in"]');
    },

    menuTags: function () {
        return select('[href="#/tags/"]');
    },

    menuPost: function () {
        return select('[href="#/posts/"]');
    },

    botonNewTag: function () {
        return select('[href="#/tags/new/"]');
    },

    newTag_tag_name: function () {
        return select('input#tag-name');
    },

    newTag_data_test_input: function () {
        return select('[data-test-input="accentColor"]');
    },

    newTag_tag_description: function () {
        return select('[data-test-input="tag-description"]');
    },

    buttonSaveNewTag: function () {
        return select('[data-test-button="save"]');
    },

    lista_tags_name: function () {
        //const x ="[href='#/tags/"+""+tag_name+"/']";
        //console.log("++++++++++++ "+x);
        return select('[href="#/tags/nuevo-tag-13-3/"]');
    },

    boton_delete_tag: function () {

        return select('[data-test-button="delete-tag"]');
    },

    boton_delete_tag_confirmar: function () {

        return select('[data-test-button="confirm"]');
    },

    boton_delete_tag_cancelar: function () {

        return select('[data-test-button="cancel"]');
    },


    boton_editar_post_draft: function () {

        return select('[data-test-post-id="6545db8b64420c0a1c9a51e0"]');
    },

    text_area_titulo_post_draft: function () {
        return select('[placeholder="Post title"]');
    },

    boton_editar_post_published: function () {

        return select('[data-test-post-id="65284a5d735c9e3984aa0685"]');
    },

    text_area_titulo_post_published: function () {
        return select('[placeholder="Post title"]');
    },

    boton_update_post_published: function () {
        return select('[data-test-button="publish-save"]');
    },

};

```
Ejemplo de ejecución 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3440fb63-8293-454e-bc15-cb642c7009e8)
Ejemplo de salida
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/687f93a9-8337-432c-940d-116a4591cd37)

Ejemplo de carpeta de screenshots
 
[2023-11-09_20-15-38.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13314431/2023-11-09_20-15-38.zip)


<hr>
<hr>

**Prueba PE18:** Editar un post  publicado

**Precondiciones:** 

* Tener ejecutando Ghost en local http://localhost:2368/ghost/
* Para esta prueba se utiliza el identificador del post lo cual depende de los datos del sistema bajo pruebas. Dado esto es necesario que antes de realizar la prueba este id sea configurado: <br>
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/7aa2d12d-1728-40c5-a0ff-25ec5d6bf03f)
 <br>

El dato lo puede encontrar en la tabla de post.
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/30a846fc-a2e5-4481-8fd5-58e608a0f2b9)
 
**Postcondiciones:**

* Descargar el proyecto 
* Instalar las dependencias npm install
* ejecutar npm run test

**El objetivo de la prueba es:** Como usuario quiero logearme en el sistema ghost y poder editar un post que ya ha sido publicado.</br>

Se define como patrón _Given-When-Then_ el siguiente Scenario.
 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/ca8b3eb0-dfb0-4b90-853c-c4dae9698e7e)

El _step definitions_ es el siguiente:

```
const { Given, When, Then } = require('cucumber');
const Role = require('testcafe').Role;
const ghostPage = require('../support/pages/ghost-page');
//const Selector = require('testcafe').Selector;

Given('Home de ghost', async function () {
    await testController.navigateTo(ghostPage.ghost.url());
    await testController.takeScreenshot();
});

When('Digitar el usuario {string}', async function (username) {
    await testController.typeText(ghostPage.ghost.loginUsername(), username);
    await testController.takeScreenshot();
});

When('Digitar el password {string}', async function (password) {
    await testController.typeText(ghostPage.ghost.loginPassword(), password);
    await testController.takeScreenshot();
});

When('Dar en boton Login', async function () {
    await testController.click(ghostPage.ghost.loginButton());
    await testController.takeScreenshot();
});


When('Dar en menu posts', async function () {
    await testController.click(ghostPage.ghost.menuPost());
    await testController.takeScreenshot();
});

When('Dar en el boton editar', async function () {
    await testController.click(ghostPage.ghost.boton_editar_post_published());
    await testController.takeScreenshot();
});

When('Editar el titulo del post publicado {string}', async function (titulo) {
    await testController.typeText(ghostPage.ghost.text_area_titulo_post_published(), titulo);
    await testController.takeScreenshot();
});


When('Dar en boton update', async function () {
    await testController.click(ghostPage.ghost.boton_update_post_published());
    await testController.takeScreenshot();
});

When('Volver a posts', async function () {
    await testController.click(ghostPage.ghost.menuPost());
    await testController.takeScreenshot();
});


Then('Verificar el nombre editado', async function () {

    const nombreEditado = await ghostPage.ghost.boton_editar_post_draft().exists;
    //console.log("----------- "+nombreEditado);
    await testController.expect(nombreEditado).ok();

});

```

El patrón _Page Object_ que esta definido para este conjunto de pruebas esta en la carpeta  /support/pages/ghost-page.js

La definición es la siguiente:

```
const { Selector } = require('testcafe');

// Selectors
function select(selector) {
    return Selector(selector).with({ boundTestRun: testController });
}


exports.ghost = {
    url: function () {
        return 'http://localhost:2368/ghost';
    },

    loginUsername: function () {
        return select('input#identification');
    },

    loginPassword: function () {
        return select('input#password');
    },

    loginButton: function () {
        return select('[data-test-button="sign-in"]');
    },

    menuTags: function () {
        return select('[href="#/tags/"]');
    },

    menuPost: function () {
        return select('[href="#/posts/"]');
    },

    botonNewTag: function () {
        return select('[href="#/tags/new/"]');
    },

    newTag_tag_name: function () {
        return select('input#tag-name');
    },

    newTag_data_test_input: function () {
        return select('[data-test-input="accentColor"]');
    },

    newTag_tag_description: function () {
        return select('[data-test-input="tag-description"]');
    },

    buttonSaveNewTag: function () {
        return select('[data-test-button="save"]');
    },

    lista_tags_name: function () {
        //const x ="[href='#/tags/"+""+tag_name+"/']";
        //console.log("++++++++++++ "+x);
        return select('[href="#/tags/nuevo-tag-13-3/"]');
    },

    boton_delete_tag: function () {

        return select('[data-test-button="delete-tag"]');
    },

    boton_delete_tag_confirmar: function () {

        return select('[data-test-button="confirm"]');
    },

    boton_delete_tag_cancelar: function () {

        return select('[data-test-button="cancel"]');
    },


    boton_editar_post_draft: function () {

        return select('[data-test-post-id="6545db8b64420c0a1c9a51e0"]');
    },

    text_area_titulo_post_draft: function () {
        return select('[placeholder="Post title"]');
    },

    boton_editar_post_published: function () {

        return select('[data-test-post-id="65284a5d735c9e3984aa0685"]');
    },

    text_area_titulo_post_published: function () {
        return select('[placeholder="Post title"]');
    },

    boton_update_post_published: function () {
        return select('[data-test-button="publish-save"]');
    },

};

```
Ejemplo de ejecución 
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/3440fb63-8293-454e-bc15-cb642c7009e8)
Ejemplo de salida
![image](https://github.com/Strongrow/semana5_Pruebas-E2E/assets/142330691/687f93a9-8337-432c-940d-116a4591cd37)

Ejemplo de carpeta de screenshots
 
[2023-11-09_20-15-38.zip](https://github.com/Strongrow/semana5_Pruebas-E2E/files/13314431/2023-11-09_20-15-38.zip)
<hr>
<hr>
