# local_sepe — SEPE teletraining tracking web service

Español: [README.es.md](README.es.md)

Moodle local plugin that implements the **tracking web service for training
actions delivered as teletraining** (*Servicio Web de Seguimiento de acciones
formativas impartidas en modalidad de teleformación*) of SEPE (*Servicio
Público de Empleo Estatal*, Spain's national public employment service). It
follows the official WSDL `ProveedorCentroTFWS` (June 2014) and the data model
for tracking teletraining actions (*Modelo de datos para el seguimiento de
acciones formativas en teleformación*, November 2019), which implement Annex V
of the Spanish ministerial order Orden TMS/369/2019.

Training centres and organisations that are accredited or registered to
deliver teletraining (online vocational training funded by the Spanish public
employment system) must expose this service so that SEPE (and the regional
tracking bodies) can query the tracking data of their training actions. A
working service is a **blocking requirement** of the accreditation/registration
procedure (self-validation in SEPE's TeleformacionWebRED application).

## Requirements

- Moodle 4.4 to 5.3. CI tests every version: 4.4, 4.5, 5.0, 5.1, 5.2 and 5.3.
- PHP 8.1 or later (the minimum required by your Moodle version) with the dom
  and libxml extensions (enabled by default).
- An endpoint reachable over HTTPS with a valid certificate (required by SEPE
  in production).
- **The web server must pass request bodies sent with
  `Transfer-Encoding: chunked` on to PHP**: SEPE's SOAP client (Axis2) sends
  chunked requests. Nginx + PHP-FPM handles this correctly; Apache with
  mod_proxy_fcgi needs `SetEnv proxy-sendcl 1` (without it, multi-chunk bodies
  arrive empty, PHP bug #60826). Check it with:
  `curl -H 'Transfer-Encoding: chunked' --data-binary @large-request.xml <endpoint>`

## Installation and configuration

1. Copy the plugin to `local/sepe` (on Moodle 5.1+: `public/local/sepe`) and
   run the upgrade (`php admin/cli/upgrade.php`).
2. In *Site administration > Plugins > Local plugins > SEPE teletraining
   tracking service > SEPE web service settings*:
   - **Web service password**: the password you will enter in SEPE's form
     together with the service URL. Only a one-way hash is stored. The
     WS-Security username is always `SEPE` (fixed by the specification).
   - **Centre identification data**: returned by `obtenerDatosCentro` until
     SEPE registers the centre through `crearCentro`. **Important**: they must
     match exactly the data declared to SEPE, because self-validation compares
     the response with what was declared.
   - **NIF user field**: the user profile field that holds the learners'
     NIF/NIE (the Spanish national identity number for citizens and
     foreigners respectively): `idnumber`, another column of the user table,
     or `profile_<shortname>`.
   - The *SEPE training actions* page is available to anyone with the
     `local/sepe:manage` capability ("Manage the SEPE tracking web service";
     by default, the manager role), even if they are not a site administrator.
     The settings still require `moodle/site:config`.
3. The endpoint URL is `https://<your-moodle>/local/sepe/endpoint.php`
   (the WSDL is served at `...endpoint.php?wsdl`).

## Implemented operations

`crearCentro`, `obtenerDatosCentro`, `crearAccion`, `obtenerAccion`,
`obtenerListaAcciones` and `eliminarAccion`, with WS-Security UsernameToken
1.0 authentication (PasswordText), SOAP 1.1 document/literal and the
protocol's return codes (0, -1, -2, 1, 2 + `ETIQUETA_ERROR`).

Training actions received from SEPE are stored verbatim (`rawxml`) and
normalised (header, specialities, tutors, participants). `obtenerAccion`
returns:

- **Actions not mapped to a course**: a faithful echo of the XML received
  (which is what the self-evaluation kit requires).
- **Actions mapped to a Moodle course** (*SEPE training actions* page): XML
  regenerated from the real course data:
  - `PARTICIPANTES` from the enrolments: users enrolled in the course (also
    those whose enrolment is suspended or expired, reported as withdrawn) who
    hold one of the site's *graded roles* (`$CFG->gradebookroles`, student by
    default) in the course context, `FECHA_ALTA`/`FECHA_BAJA` from the
    enrolment, and the identity document from the configured field (users
    without a valid NIF/NIE are skipped and noted in the debugging log);
  - `USO` from the standard log (logstore_standard must be enabled), only
    with the activity between the action's `FECHA_INICIO` and `FECHA_FIN`:
    sessions with a 1-hour inactivity cut-off (the block_dedication
    criterion), assigned to the data model's time band in which they start
    (morning 7-15h, afternoon 15-23h, night 23-7h), duration in whole hours
    with the data model's rounding (≤0.5 down, >0.5 up);
  - `SEGUIMIENTO_EVALUACION` from activity completion, quiz attempts,
    assignment submissions and gradable activities;
  - `RESULTADOS` from course completion and the final grade (5-10 scale
    × 100): 3/4 depending on the grade on completion, 5 if the action ended
    without completion, 2 if the enrolment is suspended or expired, 0 while in
    progress; `PUNTUACION_FINAL` only with result 3.
  - `INDICADOR_COMPETENCIAS_CLAVE` is reported as `01` (meets the access
    requirements).

The generated XML is cached (`local_sepe_accion.trackingxml`): `obtenerAccion`
serves the cached copy if it is less than 24 hours old and regenerates it
otherwise. The scheduled task *Refresh SEPE tracking data of mapped courses*
regenerates it daily for all mapped actions, so SEPE's requests do not have to
compute it. If a regeneration fails, the last copy is still served while it is
less than 7 days old (the maximum age SEPE accepts). Changing the mapping of an
action, or deleting the mapped course (the action becomes unmapped), discards
the cache.

## Validation with SEPE's official kit

The self-evaluation kit (`ProvCentTFVal_20161118.zip`, on sepe.es) reproduces
the self-validation test suite:

```
java -Djavax.net.ssl.trustStoreType=jks \
     -Djavax.net.ssl.trustStore=/path/truststore.jks \
     -Djavax.net.ssl.trustStorePassword=<pass> \
     -jar ProvCentTFVal.jar \
     https://<your-moodle>/local/sepe/endpoint.php '<password>' \
     pruebaDatosDelCentro_20140619.xml
```

- The JKS truststore must contain the CA of the server certificate
  (`keytool -importcert`). With a valid public certificate it is not needed.
- The "correct identification data" test compares the response of
  `obtenerDatosCentro` with the `DATOS_IDENTIFICATIVOS` of the test XML:
  set those values in the plugin settings before running the kit (and restore
  the centre's real data afterwards).
- At the end, the kit deletes the actions it creates, so it can be run again.
  If a run is interrupted halfway, clean up the data with
  `php local/sepe/cli/reset_validation_data.php --run` or the "Reset
  validation data" button on the administration page.
- It works with any JRE ≥ 6 (tested with Temurin 26). If your server does not
  accept chunked requests (see Requirements), you can disable
  `Transfer-Encoding: chunked` in the kit's `config/repository/axis2.xml` for
  local tests, but fix the server before the real self-validation.

Notes on the official artefacts: the kit's XSD
(`ACCIONES_INICIADAS_DEL_CENTRO_V11.xsd`) contains an error (the element
`FORMACION_MODALIDAD_TELEFORMACION` is declared with a trailing space in its
name) that prevents validating even SEPE's own test XML. The copy bundled in
`xsd/` fixes that space and is used in the tests to validate the generated
XML.

## Request log security

The request log never stores the WS-Security password: the content of
`Password` is replaced with `***` before the request is logged. Only the
first 4 KB of unauthenticated requests are stored, and requests larger than
5 MB are rejected with a SOAP Fault without being processed.

## Privacy (GDPR)

The plugin stores identity documents of tutors and participants received from
SEPE, and the SOAP requests/responses in a log with configurable retention.
This data is kept to meet a legal obligation (tracking of vocational training
for employment, *Formación Profesional para el Empleo*, FPE, under Orden
TMS/369/2019; the tracking body can query it for up to 90 days after the
action ends) and is not linked to Moodle accounts.

Moodle learners' data (identity document, enrolment dates, results and course
usage) is sent to SEPE and kept in the tracking XML cache. The privacy
provider declares that transfer as an external location; the export lists the
actions whose report includes the user, and deletion discards the cache of
those actions (it will be regenerated from the course, as the FPE regulations
require).

## Licence

The code of this plugin is distributed under the GPL v3 or later (full text in
`LICENSE`). © 2026 Studio LXD.

The official SEPE artefacts included for technical reasons are **not** covered
by that licence; they are the work of their owner and subject to the legal
notice of [sepe.es](https://www.sepe.es):

- `wsdl/ProveedorCentroTFWS.wsdl`: official WSDL (June 2014). Only
  modification: `soap:address` is parameterised as `@@ENDPOINTURL@@` so it can
  be served from `endpoint.php?wsdl` with the site URL.
- `xsd/ACCIONES_INICIADAS_DEL_CENTRO_V11.xsd`: official XSD, with the
  trailing-space fix documented above.
- `tests/fixtures/*.xml`: sample requests and responses from the
  `ProvCentTFVal_20161118` self-evaluation kit, used to reproduce the
  validation suite in the tests.
