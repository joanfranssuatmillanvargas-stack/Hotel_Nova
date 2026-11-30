# HotelNova

Sistema web de gestión hotelera hecho con **microservicios en Spring Boot**. Junta en un solo lugar lo que pasa en un hotel cada día: reservas, check-in y check-out, habitaciones, limpieza, mantenimiento, consumos, facturación, caja y gerencia. Cada persona entra con su usuario y ve solo lo que le toca.

![Java 21](https://img.shields.io/badge/Java-21-1F6F6B) ![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-1F6F6B) ![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas-16323A) ![Render](https://img.shields.io/badge/Desplegado%20en-Render-16323A) ![Pruebas](https://img.shields.io/badge/pruebas%20unitarias-98%20en%20verde-B88A3E)

**En vivo:** https://hotelnova-web.onrender.com
(plan gratuito de Render: la primera visita puede tardar cerca de un minuto mientras los servicios despiertan)

Proyecto del curso D-191 · Tecnología en Desarrollo de Sistemas Informáticos · Unidades Tecnológicas de Santander (UTS), 2026.

---

## La aplicación

![Página de inicio de HotelNova](docs/img/portada.png)

| Inicio de sesión | Tablero gerencial |
|---|---|
| ![Inicio de sesión](docs/img/login.png) | ![Tablero gerencial](docs/img/gerencia.png) |

| Supervisión de limpieza | Mantenimiento desde el celular |
|---|---|
| ![Reparto de habitaciones por limpiar](docs/img/supervision.png) | <img src="docs/img/mantenimiento-movil.png" alt="Pantalla de mantenimiento en el celular" width="260"> |

## Los 10 roles

Cada rol tiene su propia pantalla. Si alguien intenta entrar a una sección que no es suya, el sistema lo devuelve a su inicio.

| Rol | Qué hace |
|---|---|
| Huésped | Crea su cuenta, reserva en línea y ve sus consumos y su factura |
| Recepcionista | Registra huéspedes, hace reservas, check-in y check-out |
| Agente de reservas | Toma reservas por teléfono, correo o WhatsApp |
| Cajero | Cobra las facturas pendientes y hace el cierre de caja |
| Personal de servicios | Carga consumos (restaurante, lavandería…) a la habitación |
| Personal de limpieza | Marca las habitaciones como listas o reporta daños |
| Supervisor de limpieza | Reparte las habitaciones por limpiar entre las camareras |
| Técnico de mantenimiento | Ve los daños reportados y registra la reparación |
| Gerente | Consulta el tablero gerencial y aprueba o rechaza temporadas de tarifas |
| Administrador | Usuarios, habitaciones, tarifas y reportes |

## Arquitectura

Una aplicación web (`hotel-web`) y cuatro microservicios. Cada microservicio tiene **su propia base de datos** en MongoDB Atlas; ninguno lee la base de otro: se hablan por API REST.

```mermaid
flowchart TB
    web["hotel-web<br/>Thymeleaf + Bootstrap · 10 roles<br/>:8108"]
    web --> hab["ms-habitaciones<br/>tipos, tarifas, temporadas, estados<br/>:8101"]
    web --> res["ms-reservas<br/>disponibilidad, check-in, check-out<br/>:8102"]
    web --> hue["ms-huespedes<br/>huéspedes, acompañantes, historial<br/>:8103"]
    web --> ser["ms-servicios-facturacion<br/>consumos, facturas con IVA, pagos<br/>:8104"]
    hab --- db1[("habitacionesdb")]
    res --- db2[("reservasdb")]
    hue --- db3[("huespedesdb")]
    ser --- db4[("serviciosdb")]
    web --- db5[("usuariosdb")]
```

| Aplicación | Puerto | Base de datos | Swagger |
|---|---|---|---|
| ms-habitaciones | 8101 | habitacionesdb | `/swagger-ui.html` |
| ms-reservas | 8102 | reservasdb | `/swagger-ui.html` |
| ms-huespedes | 8103 | huespedesdb | `/swagger-ui.html` |
| ms-servicios-facturacion | 8104 | serviciosdb | `/swagger-ui.html` |
| hotel-web | 8108 | usuariosdb | — |

Todos los proyectos usan los mismos tres paquetes:

- `controlador`: las API REST (`*_apirest`) o las páginas web (`*_web`)
- `modelo`: las clases que se guardan en MongoDB y las que viajan por REST
- `repositorio`: los `MongoRepository`, `reglas_repositorio` (reglas de negocio) y `externos_repositorio` (llamadas REST a los otros microservicios)

## Así está hecho

### Permisos por rol

Un solo interceptor revisa cada petición: sin sesión, al login; con sesión pero en la sección de otro rol, de vuelta a su inicio ([ADR-001](docs/adr/ADR-001-roles-y-permisos-por-ruta.md)).

```java
private static final Map<String, Set<Rol>> PERMISOS = Map.ofEntries(
        Map.entry("/admin", Set.of(Rol.ADMINISTRADOR)),
        Map.entry("/recepcion", Set.of(Rol.RECEPCIONISTA, Rol.ADMINISTRADOR)),
        Map.entry("/gerencia", Set.of(Rol.GERENTE)),
        Map.entry("/caja", Set.of(Rol.CAJERO)),
        // ... un prefijo de ruta por cada sección
        Map.entry("/agente", Set.of(Rol.AGENTE_RESERVAS)));

@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
    // ...
    for (Map.Entry<String, Set<Rol>> p : PERMISOS.entrySet()) {
        if ((ruta.equals(p.getKey()) || ruta.startsWith(p.getKey() + "/")) && !p.getValue().contains(yo.getRol())) {
            response.sendRedirect(request.getContextPath() + yo.getRol().getInicio());
            return false;
        }
    }
    return true;
}
```

Código completo: [`FiltroSesion.java`](hotel-web/src/main/java/com/hotelnova/web/controlador/FiltroSesion.java)

### Temporadas de tarifas con aprobación del gerente

Toda temporada nueva queda `PENDIENTE` y no cambia el precio hasta que el gerente la aprueba ([ADR-008](docs/adr/ADR-008-temporadas-con-aprobacion-del-gerente.md)). Las reglas viven en `reglas_repositorio` y los errores se devuelven con su código HTTP (400, 404, 409).

```java
public Temporada decidirTemporada(String id, String decision, String gerente) {
    obligatorio(gerente, "el usuario del gerente que decide");
    // ... decision debe ser APROBADA o RECHAZADA, si no: 400
    Temporada t = temporada(id);
    if (t.getEstado() != EstadoTemporada.PENDIENTE) {
        throw conflicto("... solo se aprueban o rechazan temporadas PENDIENTES");   // 409
    }
    t.setEstado(nuevo);
    t.setRevisadaPor(gerente.trim());
    t.setRevisadaEn(LocalDateTime.now(zona));
    return temporadas.save(t);
}
```

```
GET  /api/temporadas?estado=PENDIENTE
POST /api/temporadas/{id}/aprobacion?decision=APROBADA&gerente=gerente
```

Código completo: [`reglas_repositorio.java`](ms-habitaciones/src/main/java/com/hotelnova/habitaciones/repositorio/reglas_repositorio.java)

![Tarifas por temporada aprobadas](docs/img/temporadas.png)

### Tablero gerencial que solo lee

El tablero no tiene base propia: junta por REST los reportes que ya tienen los microservicios ([ADR-009](docs/adr/ADR-009-tablero-gerencial-de-solo-lectura.md)).

```java
Map<String, Object> ocupacion = ms.objeto(HABITACIONES, "/api/habitaciones/ocupacion");
Map<String, Object> reservas  = ms.objeto(RESERVAS, "/api/reservas/reporte" + periodo);
Map<String, Object> ingresos  = ms.objeto(SERVICIOS, "/api/facturas/reporte" + periodo);
```

Código completo: [`tablero_repositorio.java`](hotel-web/src/main/java/com/hotelnova/web/repositorio/tablero_repositorio.java)

## Estructura del proyecto

```
Hotel_Nova/
├── hotel-web/                  aplicación web (Thymeleaf), inicio de sesión y permisos por rol
├── ms-habitaciones/            microservicio de habitaciones, tarifas y temporadas
├── ms-reservas/                microservicio de reservas y estadías
├── ms-huespedes/               microservicio de huéspedes
├── ms-servicios-facturacion/   microservicio de consumos, facturas y pagos
├── api/                        contrato OpenAPI
├── specs/001-hotelnova/        especificación (spec.md), plan, tareas y trazabilidad (SDD)
├── docs/adr/                   decisiones de arquitectura ADR-001 a ADR-010
├── docs/scrum/                 planning, review y retro de cada sprint, impedimentos y gráficas
├── docs/presentacion/          afiche del proyecto
├── constitution.md             reglas del proyecto para el desarrollo guiado por especificaciones
└── render.yaml                 despliegue de las 5 aplicaciones en Render
```

## Correrlo en tu computador

Necesitas Java 21, Maven (o Spring Tool Suite) y una base en MongoDB Atlas.

1. Clona el repositorio.
2. En cada proyecto, crea `src/main/resources/secreto.properties` con tu cadena de conexión. Este archivo está en `.gitignore`: **nunca lo subas a GitHub**.
   ```properties
   spring.mongodb.uri=mongodb+srv://USUARIO:CONTRASEÑA@TU-CLUSTER.mongodb.net/
   ```
3. Arranca los 4 microservicios y de último `hotel-web`:
   ```bash
   cd ms-habitaciones && mvn spring-boot:run
   # igual en ms-reservas, ms-huespedes, ms-servicios-facturacion y hotel-web
   ```
4. Abre http://localhost:8108. Los usuarios de prueba de cada rol están en [LEEME.txt](LEEME.txt); cámbialos antes de usar datos reales.

Para correr las pruebas unitarias: `mvn test` dentro de cada proyecto.

## Despliegue

Las 5 aplicaciones se despliegan en Render con Docker desde [`render.yaml`](render.yaml): en Render, *New › Blueprint*, elegir este repositorio y escribir `MONGODB_URI` cuando lo pida. La contraseña de la base solo vive en esa variable de entorno.

## Cómo lo trabajamos

- **Scrum:** 2 releases y 8 sprints, 192 puntos terminados. Un tablero de Trello por sprint; planning, review y retro de cada uno en [`docs/scrum`](docs/scrum).
- **Desarrollo guiado por especificaciones (SDD)** en el Release 2: primero la [especificación](specs/001-hotelnova/spec.md) con criterios de aceptación, después el [plan](specs/001-hotelnova/plan.md), las [tareas](specs/001-hotelnova/tasks.md) y las pruebas, y al final el código. La [matriz de trazabilidad](specs/001-hotelnova/trazabilidad.md) une cada requisito con su prueba.
- **Resultados:** 98 pruebas unitarias en verde y 34 pruebas de aceptación en Render sin fallos.

## Equipo

| Integrante | Rol en Scrum |
|---|---|
| Joan Franssuat Millán Vargas | Scrum Master y desarrollador |
| Jaider Javier Jaimes | Product Owner y desarrollador |

Docente: Julián Barney Jaimes Rincón.
