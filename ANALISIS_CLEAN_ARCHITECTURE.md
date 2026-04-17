# ANALISIS_CLEAN_ARCHITECTURE.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## 1. Dependencias Apuntan Hacia Adentro

### Evaluación: No cumple

La regla fundamental de Clean Architecture establece que las dependencias deben apuntar hacia las capas internas (Dominio). En PluriOne, las dependencias apuntan en todas direcciones:

**Violaciones detectadas:**

| Desde | Hacia | Dirección | Correcta? |
|-------|-------|-----------|-----------|
| Presentación (JSP) | Datos (EJB/DAO) | Hacia afuera | No |
| Presentación (JSP) | Infraestructura (AccesoEJB) | Hacia afuera | No |
| Aplicación (EJB Bean) | Datos (Mbd) | Hacia afuera | No (herencia) |
| Datos (Mbd) | Aplicación (EJB) | Hacia afuera | No |
| Negocio (Neg) | Infraestructura (JNDI/SQL) | Hacia afuera | No |

**Evidencia:**
```java
// JSP accede directamente a la capa de datos
Hashtable parametros = new plurione.ejb.AccesoEJB().inicializaEjbParametros().obtenerParametrosDeGrupo(idGrupo);

// EJB Bean hereda de DAO (dependencia invertida)
public class EjbCuentas extends MbdCuentas implements SessionBean { ... }

// Mbd (datos) instancia otros Mbd y hace llamadas EJB
new plurione.mbd.MbdParametros().obtenerParametrosDeGrupo(idGrupo);
new plurione.ejb.AccesoEJB().inicializaEjbMovimientos().obtieneSaldosCuentasFA(...);
```

---

## 2. Dominio Libre de Frameworks

### Evaluación: No cumple

**El dominio no existe como capa independiente.** Los objetos `Obj*` son anémicos y no contienen lógica de negocio, por lo que técnicamente no dependen de frameworks, pero esto es porque no tienen comportamiento alguno.

**Sin embargo, la lógica de dominio sí depende de frameworks:**

- `NegPrestamos` importa `java.sql.SQLException`, `javax.naming.NamingException`, `java.rmi.RemoteException`
- `HerramientasFecha` importa `java.rmi.RemoteException`, `java.sql.SQLException`, `javax.naming.NamingException`
- Los métodos de negocio declaran `throws SQLException, NamingException, RemoteException`
- `NegConstantes` codifica conocimiento de dominio como constantes en una interface (anti-patrón de constant interface)

**Evidencia:**
```java
// NegPrestamos.java — lógica financiera acoplada a infraestructura EJB
public ObjValidaPrestamo verifica(...) throws SQLException, NamingException, RemoteException {
    // Cálculos financieros puros mezclados con:
    parametros = new plurione.ejb.AccesoEJB().inicializaEjbParametros().obtenerParametrosDeGrupo(idGrupo);
}
```

---

## 3. Capas Testeables Aisladamente

### Evaluación: No cumple

**Ninguna capa es testeable aisladamente:**

- **Dominio (Obj):** Testeable solo porque es anémico — no hay lógica que probar
- **Lógica de negocio (Neg):** No testeable — depende de JNDI/EJB para ejecutarse
- **Datos (Mbd):** No testeable — requiere contenedor EJB y DataSource JNDI
- **Presentación (JSP):** No testeable — requiere contenedor servlet y EJB

**No hay tests en todo el proyecto.** La ausencia de tests y la dependencia del contenedor hacen que cualquier cambio requiera despliegue manual para verificar.

**Evidencia:**
- 0 archivos de test en todo el repositorio
- No hay mocks, stubs, ni interfaces de repositorio que permitan testeo unitario
- Los DAOs se instancian directamente (`new MbdCuentas()`) — no hay inyección

---

## 4. UI Intercambiable Sin Afectar Lógica

### Evaluación: No cumple

**La UI está profundamente acoplada a la lógica de negocio:**

- 633 JSPs con scriptlets que llaman directamente a EJBs
- No hay capa de controlador ni servicio intermedio
- La autenticación está en la vista (`validaSession.jsp`)
- La lógica de navegación está embebida en los JSPs
- No hay separación Model-View-Controller

**Cambiar la UI** (ej. migrar a React/Angular) requeriría reescribir toda la lógica de negocio que está embebida en los JSPs, no solo la vista.

---

## 5. BD Intercambiable Sin Afectar Dominio

### Evaluación: Parcial

**Parcialmente cumple:**

- **Ventaja:** El SQL está embebido en los Mbd (DAOs), no en los EJB beans ni en los JSPs
- **Desventaja:** Los Mbd usan SQL específico de la BD (funciones, sintaxis) sin abstracción
- **Desventaja:** No hay interfaces de repositorio — los EJB heredan directamente de los DAOs
- **Desventaja:** Los métodos de negocio retornan `ResultSet` en algunos casos y `Hashtable` en otros

**Cambiar de BD** requeriría modificar ~45 clases Mbd, pero al menos el cambio está centralizado en una capa.

---

## 6. Entidades con Lógica de Negocio

### Evaluación: No cumple

**Modelo anémico total.** Las 83 clases `Obj*` son exclusivamente contenedores de datos:

```java
// ObjPrestamo.java — préstamo sin lógica
public class ObjPrestamo implements Serializable {
    private double monto;
    private double tasa;
    private int numeroDePagos;
    private String estatus;
    // ... solo getters/setters
    // SIN: calcularCuota(), validarMonto(), esActivo(), amortizar()
}
```

Toda la lógica de negocio reside en:
- `NegPrestamos` (validación, cálculos financieros)
- `MbdPrestamos` (inserción, cálculos de movimientos)
- JSPs (orquestación y presentación)

---

## 7. Casos de Uso Identificables

### Evaluación: No cumple

**Los casos de uso no están encapsulados en unidades discretas.** En su lugar:

- **Préstamos:** Lógica dispersa entre `NegPrestamos` (validación), `MbdPrestamos` (cálculo + inserción), `MbdAportacion` (cálculo de movimientos), y múltiples JSPs
- **Aportaciones:** Lógica en `MbdAportacion.aportarNormal()` (580 líneas) + `NegVerificadorAportacion` (1377 líneas) + JSPs
- **Liquidaciones:** Lógica en `MbdLiquidaciones` + `NegLiquidacion` + JSPs
- **Reportes:** Lógica en `NegReportes` (1060 líneas) + `MbdReporteXxx` + JSPs

No hay un "caso de uso" como clase o módulo identificable. Cada operación financiera está fragmentada a través de múltiples capas.

---

## 8. Límites Claros Entre Capas

### Evaluación: No cumple

**No hay límites arquitectónicos definidos.** Los bordes entre capas son porosos en ambas direcciones:

```
JSP ──── AccesoEJB ──── EJB Bean ──── Mbd (DAO) ──── BD
 │           │              │             │
 │           │              │             └──► new MbdXxx() (local)
 │           │              │             └──► new AccesoEJB() (RMI circular)
 │           │              └──► extends MbdXxx (herencia)
 │           └──► new AccesoEJB() en cada llamada
 └──► scriptlets con lógica de negocio directa
```

**Problemas específicos:**
- Los EJB beans heredan de DAOs — la capa de aplicación ES la capa de datos
- Los JSPs bypassean la capa `Neg` y llaman EJBs directamente
- Los DAOs (`Mbd`) contienen lógica de negocio y llaman a otros DAOs/EJBs
- La misma clase `AccesoEJB` se usa desde JSPs, Neg (WAR), y Mbd (EJB)

---

## Resumen de Evaluación Clean Architecture

| Principio | Evaluación | Impacto |
|-----------|-----------|---------|
| Dependencias hacia adentro | No cumple | Crítico |
| Dominio libre de frameworks | No cumple | Crítico |
| Capas testeables | No cumple | Crítico |
| UI intercambiable | No cumple | Alto |
| BD intercambiable | Parcial | Medio |
| Entidades con lógica | No cumple | Crítico |
| Casos de uso identificables | No cumple | Alto |
| Límites claros | No cumple | Crítico |

**Conclusión:** La arquitectura actual es un **Modelo Anémico** con **capas porosas** donde la lógica de negocio está dispersa entre DAOs, utilidades y JSPs, sin encapsulamiento en entidades ni casos de uso. No se cumple ningún principio de Clean Architecture de forma significativa.