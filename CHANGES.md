# Changelog

## 1.2.1 (2026-12-04)

Sin cambios funcionales ni en la comunicación con el SEPE.

- `endpoint.php`, `index.php` y `cli/reset_validation_data.php` cargan
  `config.php` aunque el plugin esté enlazado con un symlink en la Moodle
  (desarrollo): con el enlace, la ruta relativa salía del árbol de Moodle y
  daba un error fatal.
- Las páginas web usan la ruta relativa de siempre en cualquier instalación
  normal y solo recurren a `DOCUMENT_ROOT` si esa ruta no existe; así nunca
  cargan el `config.php` de otra aplicación cuando Moodle está en una
  subcarpeta.

## 1.2.0 (2026-10-11)

Amplía el soporte a Moodle 4.4 y 4.5 (LTS), 5.0 y 5.1, además de 5.2 y 5.3.
Sin cambios funcionales ni en la comunicación con el SEPE.

- `$plugin->requires` pasa a Moodle 4.4 y `$plugin->supported` a `[404, 503]`.
- La página de gestión funciona con Bootstrap 4 (Moodle 4.x) y Bootstrap 5
  (Moodle 5.x): clases de los dos para la etiqueta oculta y el desplegable, y
  `styles.css` para la separación del formulario de vinculación.
- Los tests funcionan con PHPUnit 9 (Moodle 4.x) y PHPUnit 11 (Moodle 5.x):
  llevan a la vez atributos y anotaciones (`@covers`, `@dataProvider`).
- Matriz del CI ampliada a 4.4, 4.5, 5.0, 5.1, 5.2 y 5.3, con PHP 8.1 a 8.4,
  PostgreSQL 17 y MariaDB 11.4: 49 tests en verde en las 8 combinaciones.

## 1.1.0 (2026-10-11)

Compatibilidad con Moodle 5.3 y correcciones de una auditoría de seguridad,
errores y rendimiento.

**Cambian los datos de seguimiento que recibe el SEPE**:

- `USO` solo cuenta la actividad entre `FECHA_INICIO` y `FECHA_FIN` de la
  acción.
- `PARTICIPANTES` son los usuarios matriculados con un *rol calificado*
  (`$CFG->gradebookroles`), en lugar de cualquier usuario con un rol de
  arquetipo estudiante: entran los roles de alumno personalizados y salen los
  usuarios con rol pero sin matrícula.
- `obtenerAccion` sirve el XML desde una caché de hasta 24 horas, que la
  tarea programada regenera a diario.
- Las peticiones de más de 5 MB se rechazan con un SOAP Fault.

Seguridad y errores:

- El log de peticiones ya no guarda la contraseña WS-Security, y de las
  peticiones no autenticadas solo guarda los primeros 4 KB.
- La página de gestión es accesible con `local/sepe:manage` sin ser
  administrador del sitio (antes solo se registraba para quien tenía
  `moodle/site:config`).
- `require_sesskey()` en la página de gestión: un sesskey inválido daba la
  acción por no enviada sin avisar.
- El reinicio de datos (página y CLI) se ejecuta en una transacción y
  dispara el evento `data_reset`; vincular una acción dispara
  `accion_mapped`.
- Al borrar un curso, sus acciones quedan desvinculadas.
- Los eventos validan su `other` y declaran su mapping de restauración.

Rendimiento:

- La generación del XML hace un número fijo de consultas, sin consultas por
  alumno (notas, finalización y NIF, incluido el de campos de perfil), y
  pasa los participantes como subconsulta en lugar de listas `IN`.
- La tarea *Actualizar datos de seguimiento* guarda el resultado; antes lo
  generaba y lo descartaba.
- La página de gestión ya no carga todos los cursos del sitio: el selector
  busca cursos bajo demanda (autocompletado AJAX).
- La tabla de acciones no carga las columnas XML.

Otros:

- Moodle 5.3: `$plugin->supported = [502, 503]`.
- Se eliminan las columnas `userid` de `local_sepe_tutor` y
  `local_sepe_participante`, que nunca se rellenaban; el proveedor de
  privacidad pasa a cubrir la caché del XML y declara el envío de datos al
  SEPE como ubicación externa.
- `$ADMIN->fulltree` en `settings.php`, `http_response_code()` en el
  endpoint y cabecera de caché en el WSDL.
- Workflow de GitHub Actions con moodle-plugin-ci para Moodle 5.2 y 5.3.
- Verificado con PHP 8.4 y PostgreSQL 17: phpunit (49 tests) en verde
  sobre Moodle 5.2.4 y 5.3.0; phplint, phpcs, phpdoc, validate, savepoints y
  mustache en verde; actualización desde la 1.0.1 y prueba del endpoint por
  HTTP sobre 5.3.0.

## 1.0.1 (2026-08-10)

Correcciones de calidad de código, sin cambios funcionales.

- Corrige dos `@param` documentados con genéricos (`array<int, string>` en
  `acciones_page::__construct` y `array<int, \stdClass>` en
  `generator::build_participantes`), que el comprobador de phpdoc de Moodle
  contaba como lista de parámetros incompleta porque solo acepta la
  notación `tipo[]` cuando el argumento se declara `array`.
- Elimina un `global $DB;` sin uso en `generator::students()`.
- Verificado con moodle-plugin-ci 4.5.11 sobre Moodle 5.2.2 y PHP 8.4:
  phplint, phpcs, phpdoc, validate, savepoints y phpunit (28 tests,
  107 aserciones) en verde.

## 1.0.0 (2026-07-12)

- Primera versión. Implementa el Servicio Web de Seguimiento de acciones
  formativas de teleformación del SEPE (WSDL ProveedorCentroTFWS 2014-06-19,
  modelo de datos 2019-11-29) para Moodle 5.2:
  - Endpoint SOAP 1.1 document/literal con autenticación WS-Security
    UsernameToken (PasswordText) y las 6 operaciones del contrato.
  - Persistencia de centro y acciones formativas (literal + normalizada),
    con eventos de Moodle y log de peticiones con retención configurable.
  - Generación de datos reales de seguimiento desde cursos Moodle
    (participantes, uso por franjas horarias, seguimiento y evaluación,
    resultados) para acciones vinculadas a curso.
  - Página de administración: datos del centro, acciones recibidas,
    vinculación acción-curso, log y reinicio de datos de validación.
  - Proveedor de privacidad (GDPR), capacidades, tareas programadas y
    tests PHPUnit que reproducen la secuencia completa del kit de
    autoevaluación oficial.
- Verificado: 22/22 pruebas OK con el kit oficial ProvCentTFVal_20161118
  sobre HTTPS.
