# COMPONENTES.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## Módulo EJB (ModuloEJBPluriOne)

### Paquete `plurione.obj` — Objetos de Dominio (83 clases)

Objetos anémicos que implementan `Serializable`. Contienen exclusivamente campos privados, getters/setters y constructores vacíos.

| Componente | Archivos | Descripción |
|-----------|---------|-------------|
| Participantes | `ObjParticipante`, `ObjParticipanteCuenta`, `ObjParticipantePrestamo`, `ObjParticipanteDescripcion`, `ObjParticipanteReporteFac`, `ObjParticipanteUnificado`, `ObjListaParticipantes`, `ObjListaParticipantesInfMov` | Entidades de participantes y sus relaciones |
| Préstamos | `ObjPrestamo`, `ObjPrestamoInfParticipante`, `ObjValidaPrestamo` | Entidades de préstamos y validación |
| Cuentas | `ObjCuenta`, `ObjCuentaEmpresa`, `ObjCuentaLiquidada`, `ObjCuentaSaldo`, `ObjParametroCuenta` | Entidades de cuentas y saldos |
| Movimientos | `ObjMovimiento`, `ObjMovimientosPeriodosFA`, `ObjMovimientosPorFecha`, `ObjMovimientosPorPeriodo`, `ObjMovimientosPorPeriodoFA`, `ObjMovimientosPorPeriodoPP`, `ObjMovimientosVisibles`, `ObjPresentacionMovimiento` | Tipos de movimientos y presentaciones |
| Aportaciones | `ObjAportacionesBeneficiario`, `ObjDepositosExtraordinarios`, `ObjFahoAportacionExtr` | Aportaciones y depósitos |
| Liquidaciones | `ObjLiquidacion`, `ObjInformacionLiquidacion`, `ObjResultadoLiquidacion` | Liquidaciones y resultados |
| Intereses | `ObjFondo`, `ObjFondoMovimiento`, `ObjRelacionFondo`, `ObjDetalleFondo`, `ObjIntereses` | Fondos e intereses |
| Retiros | `ObjRetiro`, `ObjValidaRetiro` | Retiros y validación |
| Seguridad | `ObjUsuario`, `ObjPermiso`, `ObjPermisoGrupo`, `ObjPermisosCliente`, `ObjPermisosEjecutivoDeCuenta`, `ObjPermisosSuperusuario` | Usuarios y permisos |
| Grupos | `ObjGrupo`, `ObjGrupoConPlan`, `ObjRelacionCorporativoGrupo`, `ObjCorporativo` | Grupos y corporativos |
| Otros | `ObjBitacora`, `ObjBitacoraArchivos`, `ObjBitacoraDescripcion`, `ObjDocumento`, `ObjDocumentoParticipante`, `ObjArchivo`, `ObjMensaje`, `ObjSeguro`, `ObjSeguroBeneficiario`, `ObjTipoMovimiento`, `ObjParametro`, `ObjTipoParametroComercial`, `ObjPeriodo`, `ObjHerramienta`, `ObjValorCartera`, `ObjEmpresa`, `ObjInformacionParticipante`, `ObjDatosPersonales`, `ObjDatoTemporal`, `ObjBeneficiario`, `ObjBeneficioAdquirido`, `ObjCamposPrevios`, `ObjSaldoMovimientosFA`, `ObjSaldosMovimientosPP`, `ObjSaldoMovimientosIngEgr`, `ObjReporteAcumulados`, `ObjReporteCronogramaPrepagos`, `ObjReporteSaldosMovimientos`, `ObjReporteSolicitudesPrestamos`, `ObjResumenControlEmpresas`, `ObjResumenDeGrupos`, `Operaciones`, `UsuariosInternos`, `ObjDigitoVerificador` | Soporte, auditoría, reportes |

**Evaluación:** Anémico total — cero lógica de negocio. Solo getters/setters y `Serializable`.

---

### Paquete `plurione.dat` — Data Transfer Objects (14 clases)

| Componente | Descripción |
|-----------|-------------|
| `DatAportacionFA` | DTO para aportaciones FA (campos String para datos CSV) |
| `DatAportacionPP` | DTO para aportaciones PP |
| `DatClasificacionParticipante` | DTO para clasificación de participantes |
| `DatComboClasificion` | DTO para combos de clasificación |
| `DatComisiones` | DTO para comisiones |
| `DatInformacionParticipante` | DTO para información de participante |
| `DatIntereses` | DTO para cálculos de intereses |
| `DatInteresesPensiones` | DTO para intereses de pensiones |
| `DatLiquidacion` | DTO para liquidaciones (campos String para CSV) |
| `DatMaximoAPrestar` | DTO para máximo a prestar |
| `DatMenuOperaciones` | DTO para menú de operaciones |
| `DatPrepago` | DTO para prepagos |
| `DatPrestamo` | DTO para préstamos (campos String para CSV) |
| `DatRetiro` | DTO para retiros |

**Evaluación:** Anémicos, indistinguibles de `Obj*`. Los `Dat*` con campos String sugieren intermediarios de parsing CSV.

---

### Paquete `plurione.ejb` — Session Beans (133 archivos = ~44 Beans × 3)

Cada EJB sigue el patrón EJB 2.x: `EjbXxxBean` + `EjbXxxHome` + `EjbXxxRemote`.

| EJB Bean | Extiende | Remote Interface (métodos) |
|----------|----------|---------------------------|
| `EjbParticipantes` | `MbdParticipantes` | ~80 métodos CRUD + búsqueda |
| `EjbPrestamos` | `MbdPrestamos` | ~20 métodos CRUD + cálculos |
| `EjbCuentas` | `MbdCuentas` | ~20 métodos gestión cuentas |
| `EjbAportacion` | `MbdAportacion` | ~15 métodos aportaciones |
| `EjbMovimientos` | `MbdMovimientos` | ~15 métodos movimientos |
| `EjbLiquidaciones` | `MbdLiquidaciones` | ~10 métodos liquidaciones |
| `EjbUsuarios` | `MbdUsuarios` | ~10 métodos autenticación |
| `EjbGrupos` | `MbdGrupos` | ~10 métodos gestión grupos |
| `EjbParametros` | `MbdParametros` | ~5 métodos configuración |
| `EjbIndices` | `MbdIndices` | ~5 métodos índices financieros |
| `EjbIntereses` | `MbdIntereses` | ~10 métodos intereses |
| ... | ... | ... |

**Evaluación:** Cáscaras vacías — cero lógica de negocio. Heredan de DAOs (anti-patrón). Publican API completa del DAO sin fachada.

**AccesoEJB (Service Locator):**
- ~30 métodos `inicializaEjbXxx()` idénticos
- Cada llamada crea nuevo `InitialContext` + JNDI lookup + `PortableRemoteObject.narrow`
- No hay caché ni singleton — rendimiento degradado

---

### Paquete `plurione.mbd` — Acceso a Datos (50 archivos)

| Componente | Líneas aprox. | Tipo SQL | Lógica de negocio |
|-----------|---------------|----------|-------------------|
| `Mbd` (base) | ~200 | Conexión JDBC | Gestión de pool casero |
| `MbdAportacion` | ~800+ | Mixto | **Alta** — `aportarNormal()` 580 líneas |
| `MbdPrestamos` | ~800+ | Mixto | **Alta** — cálculos financieros |
| `MbdCuentas` | ~500+ | Mayormente Statement crudo | Media |
| `MbdLiquidaciones` | ~600+ | Statement crudo | **Alta** — lógica de liquidación |
| `MbdParticipantes` | ~800+ | Mixto | Media |
| `MbdMovimientos` | ~500+ | Mixto | Media |
| `MbdUsuarios` | ~300+ | Statement crudo | Baja |
| Otros Mbd* | ~200-400 cada uno | Mixto | Variable |

**Clase base `Mbd.java`:**
- `getConexion()`: JNDI lookup de `"pluriOnePool2"` DataSource
- `getConexionMonex()`: JNDI lookup de DataSource alternativo
- Pool casero: `static List<Connection>` con límite de 200 conexiones
- `Limpiador`: Thread daemon que cierra conexiones inactivas > 9 horas
- `returnConexion()`: Cierra ResultSet, Statement, PreparedStatement, CallableStatement, Connection

**Evaluación:** DAOs con lógica de negocio embebida. SQL injection risk por concatenación de strings. Sin abstracción de mapeo.

---

### Paquete `plurione.neg` — Utilidades de Negocio (EJB) (14 archivos)

| Componente | Líneas | Descripción | Lógica negocio |
|-----------|--------|-------------|----------------|
| `NegPrestamos` | ~868 | Cálculos de préstamos, cronogramas, validaciones | **Alta** |
| `NegConstantes` | ~707 | Constantes y enums de dominio | Constantes |
| `HerramientasVarias` | ~182 | Validación, formateo, conversión | Utilidad |
| `HerramientasFecha` | ~150 | Cálculos de fechas | Utilidad (acoplada a EJB) |
| `HerramientasArchivo` | ~100 | Manipulación de archivos | Utilidad |
| `HerramientasFormato` | ~80 | Formateo de números | Utilidad |
| `HerramientasStrings` | ~60 | Manipulación de strings | Utilidad |
| `Cripto` | ~96 | Encriptación PBE (MD5+DES) | Seguridad |
| `NegLogin` | ~74 | Generación de logins | Baja |
| `NegPassword` | ~50 | Generación de contraseñas | Baja |
| `NegParticipantes` | ~10 | Vacío | Ninguna |
| `DigitoVerificador` | ~40 | Cálculo de dígito verificador | Baja |
| `Filtro` | ~30 | Filtro de caracteres | Utilidad |
| `FuncInterfaseLong` | ~20 | Interface funcional pre-lambda | Utilidad |

**Evaluación:** `NegPrestamos` concentra lógica de negocio crítica pero está acoplada a EJB. `NegConstantes` es un repositorio de constantes sin tipo seguro (pre-Java 5).

---

## Módulo WAR (ModuloWARPluriOne)

### Paquete `plurione.neg` — Delegados de Negocio (41 archivos)

| Categoría | Componentes | Descripción |
|-----------|------------|-------------|
| Validación | `NegValidacion`, `NegVerificadorAportacion`, `NegVerificadorComisiones`, `NegVerificadorFechaIngreso`, `NegVerificadorInformacionParticipante`, `NegVerificadorIntereses`, `NegVerificadorLiquidacion`, `NegVerificadorParticipantes`, `NegVerificadorPrepago`, `NegVerificadorPrestamo`, `NegVerificadorRetiro` | Validación de CSV y datos de entrada |
| Reportes | `NegReportes`, `NegReporteFiniquito`, `NegReporteMovimientosParticipante` | Generación de reportes |
| Autenticación | `NegEntrar`, `NegJWT` | Login y tokens JWT |
| Operaciones | `NegAportacionPensiones`, `NegComisiones`, `NegCorporativo`, `NegGrupos`, `NegIntereses`, `NegLiquidacion`, `NegMovimientosVisibles`, `NegParametros`, `NegPrepagos`, `NegRepartoIntereses`, `NegRetiros`, `NegUnificar` | Orquestación de operaciones |
| Utilidades | `Neg`, `NegBitacora`, `NegCalculadora`, `NegClasificacion`, `NegDatosDeEncabezadoMenuAdministrador`, `NegDocumentos`, `NegEnvioMail`, `NegImagenes`, `NegInformacionMail`, `NegEstadoDeCuentaEmpresaPP` | Utilidades y soporte |

**Evaluación:** Mezcla de orquestadores delgados y clases con lógica pesada (`NegVerificadorAportacion`: 1377 líneas, `NegReportes`: 1060 líneas). Todas dependen de `AccesoEJB` para comunicación EJB.

---

### Paquete `plurione.ser` — Servlets (5 archivos)

| Servlet | Descripción | Problemas |
|---------|-------------|-----------|
| `ArchivoSeleccionado` | Upload de archivos | **Crítico:** Deserializa ObjectInputStream sin autenticación |
| `DownloadServlet` | Download de archivos | Mínimo, lee ResourceBundle para paths |
| `SerTraerImagen` | Recuperar imágenes | **Roto:** código EJB comentado, retorna null |
| `GenerarEstadoDeCuentaEmpresaFA_2CSV` | Genera CSV de estados de cuenta | Implementa Runnable, no HttpServlet |
| `EjecucionesRunnable` | Gestor de hilos para cálculos | HashMap estático para tracking de threads |

**Evaluación:** Servlets mínimos, sin patrón Front Controller. La mayoría de la lógica HTTP está en JSPs.

---

### Capa Web (633 JSPs + CSS + JS)

| Categoría | Directorios | JSPs aprox. |
|-----------|-------------|-------------|
| Clientes | `clientes/`, `clientesDatosPersonales/`, `clientesDocumentos/`, `clientesIncidencias/`, `clientesMensajes/`, `clientesReportes/`, `clientesUsuarios/` | ~75 |
| Operación | `operacion/`, `operacionAjustarMovimientos/`, `operacionAportaciones/`, `operacionCambios/`, `operacionComisiones/`, `operacionConsultas/`, `operacionCorporativos/`, `operacionCuentaEmpresa/`, `operacionDatosPersonales/`, `operacionDepositosExtraordinarios/`, `operacionDeshacerMovimientos/`, `operacionFondos/`, `operacionGrupos/`, `operacionHerramientas/`, `operacionIncidencias/`, `operacionIndices/`, `operacionIntereses/`, `operacionLiquidaciones/`, `operacionOperativos/`, `operacionPrepagos/`, `operacionPrestamos/`, `operacionReglas/`, `operacionReportes/`, `operacionRetiros/`, `operacionTransferencias/`, `operacionUsuarios/` | ~250+ |
| Participantes | `participantes/`, `participantesBeneficiarios/`, `participantesDatosPersonales/`, `participantesDocumentos/`, `participantesHerramientas/`, `participantesPrestamo/`, `participantesReportes/`, `participantesSeguros/` | ~95 |
| Soporte | `ayuda/`, `bitacora/`, `Estadistica/`, `llave/` | ~15 |

**Evaluación:** JSPs con scriptlets masivos (50-200+ líneas de Java). Sin JSTL, sin taglibs custom, sin framework MVC. Acceso directo a EJBs desde JSPs.