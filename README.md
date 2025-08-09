# Aprendizaje de microservicios y serverless

Este repositorio contiene una guia propia sobre lo aprendido en el curso: [Microservices and Serverless](https://www.edx.org/learn/computer-programming/ibm-microservices-and-serverless).

## Contenido

- Microservicios
- Serverless
- OpenShift

# Ingenieria de Software

## Metodologia de los 12 factores
Establecen un conjunto de caracteristicas determinantes en el ciclo de vida del software, agrupandolas en: **Code**, **Deploy**, **Operate**, que permiten guiar al desarrollador en la creación de aplicaciones eficientes y seguras.

### Code

#### 1. Codebase
- Siempre deberia usar un sistema de gestión de versiones.
- Deberia haber una relacion de uno a uno entre la aplicación desplegada y el código, facilitando el mantenimiento.
- Pueden hacer despliegues de multiples instancias de la aplicación.
- Diversos despliegues pueden tener multiples versiones (stages).

#### 2. Dependencies
- Asumir que la aplicación es tan confiable como su dependencia menos confiable.
- Declarar explicitamente todas las dependencias

#### 5. Build, release, run
- **Build:** Complilar la aplicación en una unidad ejecutable denominado _build_.
- **Release:** Unir dicho _build_ con un conjunto de configuraciones necesarias para desplegar dicha aplicación como una version única y lista para funcionar.
- **Run:** Ejecutar la aplicación.

#### 10. Dev/Prod paritiy
- Minimizar las diferencias entre los ambientes de producción y desarrollo para acelerar la implementación de nuevas funcionalidades a producción.
- Usar los mismos servicios de _backend_ para minimizar los errores entre los ambientes (bases de datos, terceros, etc)

### Deploy

#### 3. Config
- Mantener todo aquello configurable y que pueda variar en el tiempo fuera del codigo fuente a traves de archivos de configuración.
- Guardar la información sensible en variables de configuración.

#### 4. Backend services
- Una aplicación no deberia distinguir entre un servicio local y uno de terceros.
- El acceso a los servicios deberia poder ser cambiado sin afectar el codigo fuente subsecuente (contratos e interoperabilidad).

#### 6. Processes
- Deberian ser las aplicaciones sin estado (_stateless_) y no compartir nada.
- No deberian compartir memoria o sistemas de archivos.
- El acceso y el almacenamiento de los datos deberia estar centralizado.

#### 7. Port binding  
- Deberia exponer los servicios a traves de exponer un puerto de servicio (80 por ejemplo).
- Otras aplicaciones podrian hacer usos de los servicios mediante los puertos expuestos.

### Operate
#### 8. Concurrency
- Una aplicación deberia escalar (horizontalmente)
- Una aplicación deberia escalar y esto no deberia afectar la relación que tiene con otros servicios o dependencias.

#### 9. Disposability
- Una aplicación deberia estar diseñada para estar funcional en el menor tiempo posible.
- Deberia poder integrar y desplegar cambios de formar rapida y sencilla.
- Deberia escalar de forma facil.

#### 11. Logs
- Una aplicación no deberia preocuparse por almacenar logs, en cambio deberia un ambiente o infraestructura tratar los logs (lanzados al std ouput) como un stream de datos.
- Idelmente los logs deberia ser analizados con una herramienta para dicho proposito (Sentry, Datadog).

#### 12. Admin processes
- Una aplicación debe diseñarse para correr procesos de administración como migraciones de bases de datos.
- Dichos procesos de administración deben ejecutarse sobre un _release_ y configuración establecida.