# RECOMENDACIONES.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## Resumen de Priorización

Las recomendaciones se priorizan por **Impacto** (beneficio para la mantenibilidad) × **Esfuerzo** (costo de implementación).

| # | Recomendación | Impacto | Esfuerzo | Prioridad |
|---|--------------|---------|----------|-----------|
| R1 | Corregir vulnerabilidades de seguridad críticas | Crítico | Bajo | **P1 — Inmediata** |
| R2 | Eliminar SQL injection | Crítico | Medio | **P1 — Inmediata** |
| R3 | Separar lógica de negocio de JSPs | Alto | Alto | **P2 — Corto plazo** |
| R4 | Eliminar herencia EJB→DAO | Alto | Medio | **P2 — Corto plazo** |
| R5 | Extraer modelo de dominio rico | Alto | Alto | **P3 — Mediano plazo** |
| R6 | Implementar manejo de errores estructurado | Medio | Bajo | **P2 — Corto plazo** |
| R7 | Introducir testing automatizado | Alto | Medio | **P2 — Corto plazo** |
| R8 | Migrar de EJB 2.x a tecnología moderna | Alto | Muy alto | **P4 — Largo plazo** |
| R9 | Actualizar dependencias obsoletas | Medio | Bajo | **P2 — Corto plazo** |
| R10 | Implementar conexión pooling profesional | Medio | Bajo | **P2 — Corto plazo** |

---

## R1 — Corregir Vulnerabilidades de Seguridad Críticas

### Problema

| Vulnerabilidad | Archivo | Severidad |
|---------------|---------|-----------|
| **Clave JWT hardcodeada** | `NegJWT.java` — secreto `#aLaViboraV1boraDeLaMar_` | Crítica |
| **Deserialización insegura** | `ArchivoSeleccionado.java` — `ObjectInputStream` sin autenticación | Crítica |
| **Autenticación por inclusión JSP** | `validaSession.jsp` — sin filtro servlet | Alta |
| **Credenciales SMTP en código** | `NegEnvioMail.java` — configuración mail en main | Media |

### Acciones

1. **JWT**: Mover secreto a variable de entorno o vault. Rotar la clave actual inmediatamente.
2. **Deserialización**: Eliminar `ObjectInputStream` de `ArchivoSeleccionado.java`. Reemplazar con upload seguro (multipart form). Agregar autenticación al servlet.
3. **Autenticación**: Implementar `javax.servlet.Filter` para verificación de sesión. Eliminar `validaSession.jsp`.
4. **SMTP**: Mover configuración a archivo properties externo o JNDI resource.

---

## R2 — Eliminar SQL Injection

### Problema

Múltiples clases `Mbd*` usan `Statement` con concatenación de strings:

```java
// MbdCuentas.java — VULNERABLE
rst = stmt.executeQuery("SELECT idCuenta FROM cuentas WHERE idParticipante = " + idParticipante);

// MbdLiquidaciones.java — VULNERABLE
stmt.executeUpdate("UPDATE cuentas SET estatus = '"+tipoLiquidacion+"' WHERE idCuenta = " + idCuenta);
```

### Acciones

1. **Inmediato**: Convertir TODOS los `Statement` con concatenación a `PreparedStatement` con parámetros `?`.
2. **Priorizar por riesgo**: Empezar por métodos que reciben input de usuario (login, búsqueda, formularios).
3. **Auditoría**: Buscar patrón `executeQuery("... + ...)` y `executeUpdate("... + ...)` en todos los Mbd.
4. **Validación**: Agregar validación de input en la capa de servicio (no solo en BD).

### Archivos Prioritarios

| Archivo | Riesgo |
|---------|--------|
| `MbdCuentas.java` | Alto — casi todos los métodos usan concatenación |
| `MbdLiquidaciones.java` | Alto — INSERT y UPDATE con concatenación |
| `MbdParticipantes.java` | Alto — búsquedas con concatenación |
| `MbdPrestamos.java` | Medio — mezcla PreparedStatement y Statement |
| `MbdAportacion.java` | Medio — principalmente PreparedStatement pero tiene excepciones |

---

## R3 — Separar Lógica de Negocio de JSPs

### Problema

633 JSPs con 50-200+ líneas de scriptlets Java. Los JSPs llaman directamente a EJBs sin capa intermedia.

### Estrategia Gradual

**Fase 1 — Introducir capa Controller (1-2 meses)**
1. Crear servlets Controller (patrón Front Controller)
2. Mover lógica de negocio de JSPs a clases de servicio
3. JSPs solo renderizan datos pasados por el Controller

**Fase 2 — Extraer Tag Libraries (1-2 meses)**
1. Crear custom tags para lógica de presentación repetitiva
2. Reemplazar scriptlets con JSTL + custom tags
3. Eliminar acceso directo a EJBs desde JSPs

**Fase 3 — Migrar a framework moderno (largo plazo)**
1. Evaluar Spring MVC o Jakarta EE (JAX-RS/JSF)
2. Migrar módulo por módulo

### Ejemplo de Refactorización

**Antes (JSP con scriptlet):**
```jsp
<%
    Hashtable parametros = new plurione.ejb.AccesoEJB().inicializaEjbParametros().obtenerParametrosDeGrupo(idGrupo);
    ObjParticipante participante = new plurione.ejb.AccesoEJB().inicializaEjbParticipantes().buscaParticipante(id);
%>
<p><%= participante.getNombre() %></p>
```

**Después (Controller + JSTL):**
```java
// ParticipanteController.java
public class ParticipanteController extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        String id = req.getParameter("id");
        ParticipanteService service = new ParticipanteService();
        ObjParticipante p = service.buscarParticipante(id);
        req.setAttribute("participante", p);
        req.getRequestDispatcher("/participantes/detalle.jsp").forward(req, resp);
    }
}
```
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<p><c:out value="${participante.nombre}"/></p>
```

---

## R4 — Eliminar Herencia EJB → DAO

### Problema

Los EJB Beans heredan de DAOs, fusionando las capas de aplicación y datos:

```java
public class EjbCuentas extends MbdCuentas implements SessionBean { ... }
```

### Acciones

1. **Refactorizar a composición**: EJB Bean debe tener una referencia a DAO, no heredar de él.
2. **Crear interfaces de servicio**: Definir interfaces de fachada que expongan solo operaciones de negocio, no la API completa del DAO.

**Antes:**
```java
public class EjbCuentas extends MbdCuentas implements SessionBean { ... }
// Remote interface expone TODOS los métodos de MbdCuentas (~20 métodos CRUD)
```

**Después:**
```java
public class EjbCuentas implements SessionBean {
    private MbdCuentas mbdCuentas = new MbdCuentas();
    // Remote interface expone solo métodos de negocio relevantes
}
```

3. **Reducir API del Remote interface**: De ~20 métodos CRUD a 5-10 métodos de caso de uso.
4. **Eliminar Service Locator duplicado**: `AccesoEJB` se instancia en cada llamada — convertir a singleton o usar inyección.

---

## R5 — Extraer Modelo de Dominio Rico

### Problema

83 clases `Obj*` son anémicas (solo getters/setters). La lógica de negocio está dispersa en Mbd, Neg y JSPs.

### Estrategia Gradual

**Fase 1 — Identificar agregados raíz (1-2 meses)**
1. `Participante` (agregado: cuenta, movimientos, datos personales)
2. `Prestamo` (agregado: cronograma, validaciones, amortización)
3. `Aportacion` (agregado: aportación FA/PP, movimientos)
4. `Liquidacion` (agregado: intereses, retiros, cálculos)

**Fase 2 — Mover lógica al dominio (2-3 meses)**
1. Mover cálculos financieros de `NegPrestamos` a `Prestamo.calcularCronograma()`
2. Mover validaciones de `NegVerificador*` a métodos de dominio
3. Mover constantes de `NegConstantes` a enums Java 5+

**Fase 3 — Crear interfaces de repositorio (1-2 meses)**
```java
public interface ParticipanteRepository {
    Participante buscarPorId(int id);
    Participante buscarPorClave(String clave, int idGrupo);
    void guardar(Participante participante);
}
```

---

## R6 — Implementar Manejo de Errores Estructurado

### Problema

Patrón universal: `catch(Exception e) { e.printStackTrace(); }` sin re-throw ni logging framework.

### Acciones

1. **Introducir SLF4J + Logback** como framework de logging.
2. **Crear jerarquía de excepciones**:
   ```java
   PlurioneException (raíz)
   ├── NegocioException (lógica de negocio)
   │   ├── ValidacionException
   │   ├── PrestamoException
   │   └── LiquidacionException
   ├── DatosException (acceso a datos)
   └── SeguridadException (autenticación/autorización)
   ```
3. **Reemplazar `e.printStackTrace()`** por `logger.error("mensaje", e)` con contexto.
4. **Eliminar `throws SQLException, NamingException, RemoteException`** de interfaces de negocio — envolver en excepciones de dominio.

---

## R7 — Introducir Testing Automatizado

### Problema

0 archivos de test. junit-4.11.jar incluido pero no utilizado.

### Estrategia

**Fase 1 — Tests de dominio (1-2 meses)**
1. Agregar JUnit 5 + Mockito al proyecto
2. Crear tests unitarios para lógica financiera extraída del dominio:
   - `PrestamoTest`: cálculos de cronograma, validaciones
   - `HerramientasVariasTest`: conversiones de tasa, validaciones de formato
   - `HerramientasFechaTest`: cálculos de fecha

**Fase 2 — Tests de integración (2-3 meses)**
1. Configurar BD de test (H2 o Docker)
2. Tests de integración para DAOs principales
3. Tests de servicio para casos de uso críticos

**Fase 3 — Tests E2E (3-6 meses)**
1. Selenium o similar para flujos principales
2. Tests de regresión para operaciones financieras

---

## R8 — Migrar de EJB 2.x a Tecnología Moderna

### Problema

Arquitectura EJB 2.x (2001-2003) con JNDI lookup, Home/Remote, sin anotaciones, sin inyección.

### Estrategia de Migración (Largo Plazo)

**Opción A: Spring Boot (Recomendada)**
- Migración gradual: módulo por módulo
- Spring Data JPA reemplaza JDBC crudo
- Spring Security reemplaza autenticación manual
- Thymeleaf o REST API reemplaza JSPs
- Inversión de control reemplaza Service Locator

**Opción B: Jakarta EE Moderno**
- Migrar a EJB 3.x/4.x con anotaciones
- JPA reemplaza JDBC
- CDI reemplaza Service Locator
- JSF o JAX-RS reemplaza JSPs

### Plan de Migración (12-18 meses)

1. **Mes 1-2**: Extraer interfaces de repositorio + servicio
2. **Mes 3-4**: Implementar repositorios JPA en paralelo con JDBC
3. **Mes 5-8**: Migrar lógica de negocio a servicios Spring/EJB3
4. **Mes 9-12**: Migrar presentación (JSP → REST API + frontend)
5. **Mes 13-18**: Migrar módulos restantes + testing E2E

---

## R9 — Actualizar Dependencias Obsoletas

### Acciones Inmediatas

| Dependencia | Versión Actual | Versión Recomendada | Acción |
|-------------|---------------|-------------------|--------|
| Apache Axis | 1.4 | Eliminar o migrar a JAX-WS | Axis 1.x es EOL y tiene vulnerabilidades |
| commons-logging | 1.1.1 | SLF4J + Logback | Reemplazar para logging estructurado |
| cos.jar | Desconocida | Apache Commons FileUpload | O'Reilly cos es obsoleta |
| java-jwt | 3.9.0 | 4.x | Actualizar por seguridad |
| jjwt | 0.9.1 | 0.12.x | Actualizar por seguridad |
| junit | 4.11 | JUnit 5 | Actualizar framework de testing |

---

## R10 — Implementar Conexión Pooling Profesional

### Problema

Pool casero con `static List<Connection>` (límite 200) y Thread `Limpiador` (9 horas).

### Acciones

1. **Usar DataSource del contenedor** (GlassFish/JBoss) con pooling configurado.
2. **Eliminar `List<Connection> LIST_CONEXIONES`** y `Limpiador`.
3. **Usar try-with-resources** para cierre automático de conexiones:
   ```java
   try (Connection conn = dataSource.getConnection();
        PreparedStatement ps = conn.prepareStatement(sql)) {
       // ...
   } // Auto-close
   ```
4. **Configurar pool en el servidor de aplicaciones** con parámetros adecuados (max connections, timeout, validation query).

---

## Próximos Pasos Priorizados

| Orden | Acción | Tiempo estimado | Predecesor |
|-------|--------|----------------|------------|
| 1 | R1: Corregir vulnerabilidades de seguridad | 1-2 semanas | Ninguno |
| 2 | R2: Eliminar SQL injection | 2-4 semanas | Ninguno |
| 3 | R10: Pool de conexiones profesional | 1 semana | Ninguno |
| 4 | R6: Manejo de errores estructurado | 2-3 semanas | Ninguno |
| 5 | R9: Actualizar dependencias | 1-2 semanas | Ninguno |
| 6 | R4: Eliminar herencia EJB→DAO | 3-4 semanas | R6 (excepciones) |
| 7 | R7: Testing automatizado | 4-6 semanas | R4 (interfaces de servicio) |
| 8 | R3: Separar JSPs | 8-12 semanas | R4 (fachadas de servicio) |
| 9 | R5: Modelo de dominio rico | 8-12 semanas | R4 + R7 |
| 10 | R8: Migración tecnológica | 12-18 meses | R3 + R5 + R7 |