# DEPENDENCIAS.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## Mapa de Dependencias Internas

### Diagrama de Dependencias

```
┌─────────────────────────────────────────────────────────────┐
│                    CAPA PRESENTACIÓN                         │
│                                                              │
│  JSP ───────────► Neg* (WAR) ──────────► AccesoEJB         │
│  │                  │                      │ (JNDI Lookup)    │
│  │                  │                      │                   │
│  │                  └──────────────────────┘                  │
│  │                                                         │
│  └─────────────────────► AccesoEJB (bypass de Neg*)        │
└─────────────────────────────┬───────────────────────────────┘
                              │ RMI/IIOP
┌─────────────────────────────▼───────────────────────────────┐
│                    CAPA APLICACIÓN                            │
│                                                              │
│  EJB Bean (44) ──► extiende ──► Mbd (DAO)                  │
│  EJB Remote ────────────────────► publica API DAO completa  │
│  AccesoEJB ◄─── invocado desde Mbd y Neg                   │
└─────────────────────────────┬───────────────────────────────┘
                              │ herencia / instanciación
┌─────────────────────────────▼───────────────────────────────┐
│                    CAPA DOMINIO / DATOS                       │
│                                                              │
│  Mbd (DAO) ───► JDBC ───► Base de Datos                    │
│     │                                                        │
│     ├──► new MbdXxx() (instancia otro DAO local)            │
│     ├──► new AccesoEJB() (RMI circular a sí mismo)         │
│     └──► Obj* (objetos anémicos)                             │
│                                                              │
│  Neg (EJB) ──► AccesoEJB ──► EJB Remote                    │
│     └──► Obj*, Dat*                                          │
└─────────────────────────────────────────────────────────────┘
```

### Matriz de Dependencias entre Paquetes

| Desde \ Hacia | obj | dat | ejb | mbd | neg(EJB) | neg(WAR) | ser | JSP |
|---------------|-----|-----|-----|-----|----------|----------|-----|-----|
| **obj** | - | No | No | No | No | No | No | No |
| **dat** | No | - | No | No | No | No | No | No |
| **ejb** | Sí | No | Sí | **Herencia** | Sí | No | No | No |
| **mbd** | Sí | No | Sí | Sí | No | No | No | No |
| **neg(EJB)** | Sí | Sí | Sí | No | - | No | No | No |
| **neg(WAR)** | Sí | No | Sí | No | No | - | No | No |
| **ser** | Sí | No | Sí | No | No | Sí | - | No |
| **JSP** | Sí | No | Sí | No | Sí | Sí | No | - |

**Leyenda:** Sí = depende de; No = no depende de; Herencia = hereda de

### Dependencias Circulares

```
ejb ──herencia──► mbd ──new AccesoEJB()──► ejb
```

Los EJB Beans heredan de Mbd (DAO), y los Mbd instancian AccesoEJB para hacer llamadas RMI a otros EJBs. Esto crea una **dependencia circular** entre la capa de aplicación y la capa de datos.

---

## Dependencias Externas

### Bibliotecas (jars/)

| JAR | Versión | Propósito | Estado |
|-----|---------|-----------|--------|
| `activation.jar` | Desconocida | JavaBeans Activation Framework | Legacy — incluida en Java 6+ |
| `axis-1.4.jar` | 1.4 | Apache Axis (SOAP Web Services) | **Obsoleta** — Axis 1.x es EOL |
| `commons-discovery-0.4.jar` | 0.4 | Service discovery para Axis | Obsoleta — dependencia de Axis |
| `commons-logging-1.1.1.jar` | 1.1.1 | Abstracción de logging | **Obsoleta** — reemplazada por SLF4J |
| `cos.jar` | Desconocida | O'Reilly Servlet File Upload | **Obsoleta** — reemplazada por Apache Commons FileUpload |
| `java-jwt-3.9.0.jar` | 3.9.0 | Auth0 JWT Library | Desactualizada — versión actual es 4.x |
| `jjwt-0.9.1.jar` | 0.9.1 | JSON Web Token | Desactualizada — versión actual es 0.12.x |
| `junit-4.11.jar` | 4.11 | Testing | Desactualizada — versión actual es 4.13.2 / 5.x |
| `mail.jar` | Desconocida | JavaMail API | Incluida en Java EE |
| `pd4ml.jar` + `pd4ml_tl.jar` | Desconocida | Generación PDF desde HTML | Comercial |
| `ss_css2.jar` | Desconocida | Parser CSS para PD4ML | Dependencia de PD4ML |

### Dependencias Implícitas (Java EE)

| API | Versión | Nota |
|-----|---------|------|
| Servlet API | 2.3 | Especificación de 2001 |
| EJB API | 2.x | Home/Remote pattern |
| JNDI | N/A | Service Locator |
| JDBC | N/A | DataSource pooling |
| JSP | 1.2 | Sin JSTL |
| JavaMail | N/A | SMTP |
| RMI/IIOP | N/A | Comunicación EJB remota |

---

## Dependencias por Capa

### Presentación (JSP) → Dependencias

| Dependencia | Tipo | Acoplamiento |
|-------------|------|--------------|
| `plurione.ejb.AccesoEJB` | Directo | **Crítico** — JSPs instancian directamente |
| `plurione.obj.*` | Directo | **Alto** — JSPs manipulan Objs directamente |
| `plurione.neg.*` (WAR) | Directo | Medio — Algunos JSPs usan delegados |
| `javax.servlet.*` | API | Bajo — estándar |
| `javax.naming.*` | API | **Alto** — JNDI en JSPs |

### Aplicación (EJB) → Dependencias

| Dependencia | Tipo | Acoplamiento |
|-------------|------|--------------|
| `plurione.mbd.*` | Herencia | **Crítico** — EJB extiende DAO |
| `plurione.obj.*` | Directo | Alto — retorno y parámetros |
| `plurione.dat.*` | Directo | Medio — DTOs en algunos métodos |
| `javax.ejb.*` | API | Bajo — estándar EJB 2.x |
| `java.sql.*` | API | **Crítico** — SQLException en interfaces Remote |

### Datos (Mbd) → Dependencias

| Dependencia | Tipo | Acoplamiento |
|-------------|------|--------------|
| `javax.sql.DataSource` | API | Bajo — JNDI lookup |
| `java.sql.*` | API | Bajo — JDBC estándar |
| `plurione.obj.*` | Directo | Alto — mapeo ResultSet→Obj |
| `plurione.ejb.AccesoEJB` | Directo | **Crítico** — DAO llama a EJB (circular) |
| `plurione.mbd.*` | Directo | Alto — DAOs se instancian entre sí |

### Negocio (Neg) → Dependencias

| Dependencia | Tipo | Acoplamiento |
|-------------|------|--------------|
| `plurione.ejb.AccesoEJB` | Directo | **Crítico** — JNDI en cada operación |
| `plurione.obj.*` | Directo | Alto — uso de Objs |
| `plurione.dat.*` | Directo | Medio — CSV parsing |
| `java.sql.SQLException` | API | **Alto** — excepciones de infraestructura |
| `javax.naming.NamingException` | API | **Alto** — excepciones de infraestructura |
| `java.rmi.RemoteException` | API | **Alto** — excepciones de infraestructura |

---

## Dependencias de Base de Datos

### Conexiones

| DataSource JNDI | Propósito |
|----------------|-----------|
| `pluriOnePool2` | Conexión principal a BD |
| `dcorp.DSDCorpTransaccional` | Conexión secundaria (sistema externo) |

### Gestión de Conexiones

- **Pool casero**: `static List<Connection>` con límite de 200 conexiones
- **Limpieza**: Thread `Limpiador` con timer de 9 horas
- **Sin pool profesional**: No usa HikariCP, c3p0, ni conexión pooling del contenedor adecuadamente
- **Cierre manual**: `returnConexion()` cierra ResultSet → Statement → Connection manualmente

### Tablas Inferidas (desde código SQL)

| Tabla | Mbd correspondiente |
|-------|---------------------|
| `participantes` | MbdParticipantes |
| `cuentas` | MbdCuentas |
| `prestamos` | MbdPrestamos |
| `movimientos` | MbdMovimientos |
| `aportaciones` (implícita) | MbdAportacion |
| `liquidaciones` (implícita) | MbdLiquidaciones |
| `grupos` | MbdGrupos |
| `usuarios` | MbdUsuarios |
| `parametros` | MbdParametros |
| `parametrosCuentas` | MbdParametrosCuentas |
| `intereses` (implícita) | MbdIntereses |
| `fondos` (implícita) | MbdFondos |
| `beneficiarios` (implícita) | MbdBeneficiarios |
| `bitacora` (implícita) | MbdBitacora |
| `seguros` (implícita) | MbdSeguros |
| `cuentaEmpresa` (implícita) | MbdCuentas |
| `mensajes` (implícita) | MbdMensajes |
| `documentos` (implícita) | MbdDocumentos |
| `prepagos` (implícita) | MbdPrepagos |
| `retiros` (implícita) | MbdRetiros |
| `indices` (implícita) | MbdIndices |
| `tipoMovimientos` (implícita) | MbdTipoMovimientos |
| `digitosVerificadores` (implícita) | MbdDigitosVerificadores |
| `corporativos` (implícita) | MbdCorporativos |
| `datosTemporales` (implícita) | MbdDatosTemporales |

---

## Violaciones de Dependencias

### Violaciones Críticas

1. **Presentación → Datos**: JSPs instancian `AccesoEJB` y llaman EJB Remote (que es API de DAO)
2. **Aplicación → Datos (herencia)**: EJB Bean `extends MbdXxx` — la capa de aplicación ES la capa de datos
3. **Datos → Aplicación (circular)**: Mbd instancia `AccesoEJB` para llamar otros EJBs vía RMI
4. **Negocio → Infraestructura**: `NegPrestamos` depende de `SQLException`, `NamingException`, `RemoteException`

### Violaciones Mayores

1. **Presentación → Dominio directo**: JSPs manipulan `Obj*` directamente sin capa intermedia
2. **Datos con lógica de negocio**: `MbdAportacion`, `MbdPrestamos`, `MbdLiquidaciones` contienen cálculos financieros
3. **Service Locator sin caché**: `AccesoEJB` se instancia en cada llamada — no hay singleton

### Violaciones Menores

1. **Hashtable como paso de parámetros**: `parametros.get("34")` — claves numéricas mágicas
2. **Tipos inconsistentes**: `Dat*` usa String para campos numéricos, `Obj*` usa tipos primitivos
3. **Dos patrones de invocación**: `new MbdXxx()` vs `new AccesoEJB().inicializaEjbXxx()` sin criterio claro