En esta parte del proyeto se desarrolla la parte FRONT de nuestro poryecto de catalogo de curos.
Se hace uso de Angular y Typescript.

Entorno de trabajo totalmente nuevo para mi.


Entorno de trabajo 
Sistema Operativo : Windows 10 PRO 
git version 2.22.0.windows.1
Visual Studio 16.2.5
node v10.16.3
npm 6.9.0
Angular 8.2.7

Como toda esta parte es nueva para mi, empiezo acudiendo a la página oficial de [Angular](https://angular.io/).
Ahí explican como montar el entorno de trabajo. Me bajo node.js. Node.js ya viene con npm que es el gestor de librerías o paquetes con los se va a trabajar.
Depues hay que bajar angular CLI. Sive para generar proyectos, componentes.
Para instalarlo 
npm install -g @angular/cli.

Y ya nos podríamos crear nuestra primera aplicación y abrirla con Visual Studio.
El primer día del reto y casi el segundo, fue casi todo de documentarme sobre angular y Typscript.
Basado en el desarrollo de componentes, en el que se relaciona una clase, con una plantilla y su hoja de estilos.
Afortunadamente, esto ya no es javascript, ya para alguien que biene de java, es entendible. Después de preparar la parte back y seguir documentandome sobre el tema, llega el momento de empezar.

Hago una pequeña maqueta, mirando [esta pagina](https://www.w3schools.com/html/html_form_input_types.asp) aunque mi valía para el diseño es nula. Afortunadametne son dos páginas y no muy complejas.

Llega la parte del desarrollo. Afortunadamente, creando componentes con angula CLI te evitas muchos temas de configuración y de tener que meter mano a archivos como app.module.ts.

Para este desarrollo se generan dos componentes. crear-curso-component.ts y curso-listado-component.ts.
Empiezo por la del listado. Se genera un servicio para conectar con nuestra API REST. Este servicio gestionará la consulta y el alta. También se hace un servicio para hacer la busqueda de profesores que alimentará el combo de profesores de la pagina de alta. Como comento estos servcios harán las llamadas http para la recuperación y alta de datos.
Nuestros componentes inyectarán los servios y delegarán las operaciones http.
También hay que inyectar el modulo de Routing, para poder hacer el salto entre paginas. Este ha sido uno de los tantos retos con los que me enfrente en estos 3-4 días trabajando con Angular. No he conseguido que ser refresque la pagina del listado de cursos una vez dada de alta.

La paginación la gestioné con el módulo ngx-pagination.
npm install ngx-pagination --save
Me llevó bastante tiempo encontrar un componente. La verdad es que hay muchos módulos y según he ido avanzando, me iba dando cuenta que había componente que ofrecian mucha mas funcionalidad. Por ejemplo el ngx-datatable para el tema de ordenamiento de columnas y demás.

Al final como la consulta había que ordenarla en el servidor, las fechas de ordenación(botones) utilicé Font Awesome.
Para estos hay que configurar angular json y app.module.js.
ngular font awesome para añadir el boton de sort
https://www.npmjs.com/package/@fortawesome/angular-fontawesome
<fa-icon [icon]="faSort"></fa-icon>

Bootstrap también requiere configuración ahí.

Se utiliza ng-selec para el combo de seleccion de profesores y de nivel. 
para incluir ng-selec
https://www.npmjs.com/package/@ng-select/ng-select
https://stackblitz.com/edit/ng-select

Otro tema que me ha llevado tiempo, ha sido el tema de los test. Aunque al final he conseguido una buena cobertura.
servicios y test
https://stackblitz.com/angular/mxkjdlbppdp?file=src%2Fapp%2Fheroes%2Fheroes.service.ts

instalo npm i @angular/http para los test
Comandos para pasar test ;

npm run test -- --code-coverage
ng test --no-watch --code-coverage

npm run ng -- generate component
npm run ng -- generate service

ng build --prod
npm run build


