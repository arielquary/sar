# ANALISIS_CLEAN_CODE.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## 1. Nombres Significativos

### Evaluación: Parcial

**Cumple:**
- Los paquetes tienen nombres descriptivos: `plurione.ejb`, `plurione.mbd`, `plurione.obj`, `plurione.neg`
- Los EJBs siguen una convención consistente: `EjbXxx` / `EjbXxxHome` / `EjbXxxRemote`
- Los DAOs siguen patrón `MbdXxx`
- Los objetos de dominio siguen patrón `ObjXxx`

**No cumple:**
- `Mbd` como prefijo no es significativo — no indica "acceso a datos" ni sigue convención Java
- Abreviaturas crípticas: `Mbd` (¿Manejo Base de Datos?), `Dat` vs `Obj` sin distinción clara
- Claves de Hashtable numéricas: `parametros.get("34")`, `parametros.get("98")` — incomprensibles
- `Neg` como prefijo es genérico — no describe responsabilidad específica
- `Obj` como prefijo es redundante — todo es un objeto

**Evidencia:**
```java
// MbdCuentas.java — Hashtable con claves numéricas
parametros = new plurione.ejb.AccesoEJB().inicializaEjbParametros().obtenerParametrosDeGrupo(idGrupo);
String porcentaje = (String) parametros.get("34"); // ¿Qué significa "34"?
```

---

## 2. Funciones Pequeñas (<20 líneas, una sola cosa)

### Evaluación: No cumple

**No cumple:**
- `MbdAportacion.aportarNormal()`: ~580 líneas — maneja toda la lógica de aportación
- `NegPrestamos.obtenerCronograma()`: ~200+ líneas con 7+ ramas de cálculo de intereses
- `NegVerificadorAportacion`: ~1377 líneas en una sola clase
- `NegReportes`: ~1060 líneas en una sola clase
- `MbdPrestamos.insertarPrestamosEnMovimientos()`: ~150+ líneas de cálculos financieros + SQL

**Evidencia:**
```java
// MbdAportacion.java — método de 580 líneas que hace TODO
public void aportarNormal(...) throws SQLException, NamingException, RemoteException {
    // Crear participante
    // Crear cuenta
    // Insertar clasificación
    // Insertar dígito verificador
    // Insertar movimiento
    // Procesar plan FA
    // Procesar plan PP
    // Manejar deducciones FONAC
    // ...
}
```

**No cumple:**
- La mayoría de métodos en Mbd superan las 50 líneas
- Los métodos JSP contienen bloques de scriptlets de 50-200+ líneas

---

## 3. Sin Efectos Secundarios Ocultos

### Evaluación: No cumple

**No cumple:**
- Los métodos de Mbd modifican la BD y tienen lógica de negocio simultáneamente
- `MbdAportacion.aportarNormal()` crea participantes, cuentas, movimientos y cálculos en un solo método
- `AccesoEJB.inicializaEjbXxx()` crea una nueva conexión JNDI cada vez — efecto secundario de recursos
- Los métodos estáticos en `HerramientasVarias` y `HerramientasFecha` hacen lookups EJB
- Los EJB beans heredan de DAOs — el estado del DAO (conexión) se comparte con el EJB

**Evidencia:**
```java
// Cada llamada crea un nuevo contexto JNDI y conexión
mensajes = new plurione.ejb.AccesoEJB().inicializaEjbMensajes().obtieneMensajesCliente(...);
// Efecto secundario: leak de recursos si no se cierra
```

---

## 4. DRY (Sin Duplicación)

### Evaluación: No cumple

**Duplicación significativa:**
- **Patrón EJB:** Cada EJB repite el mismo boilerplate (ejbCreate, ejbRemove, ejbActivate, ejbPassivate, setSessionContext) — 44 beans × 5 métodos = 220 líneas idénticas
- **Patrón Mbd:** Cada DAO repite el patrón `getConexion()` → `Statement`/`PreparedStatement` → `ResultSet` → `returnConexion()` — sin abstracción
- **Patrón AccesoEJB:** Los ~30 métodos `inicializaEjbXxx()` son idénticos salvo el nombre del EJB y las clases
- **Patrón JSP:** Las cabeceras de sesión, menús y validación se repiten en cada JSP sin inclusión centralizada
- **Mapeo ResultSet→Obj:** Cada método de Mbd mapea columnas una por una — sin mapper genérico

**Evidencia:**
```java
// AccesoEJB.java — 30+ métodos virtualmente idénticos
public EjbAportacionRemote inicializaEjbAportacion() {
    EjbAportacionRemote ejbAportacionRemote = null;
    EjbAportacionHome ejbAportacionHome = null;
    try {
        Context context = getInitialContext();
        Object ref = context.lookup("Ejb2Aportacion");
        ejbAportacionHome = (EjbAportacionHome) PortableRemoteObject.narrow(ref, EjbAportacionHome.class);
        ejbAportacionRemote = ejbAportacionHome.create();
    } catch (Exception e) { e.printStackTrace(); }
    return ejbAportacionRemote;
}
// ... repetido 30+ veces con solo cambios de tipo
```

---

## 5. Comentarios Solo Donde Necesarios

### Evaluación: Parcial

**Cumple:**
- La mayoría del código no tiene comentarios excesivos

**No cumple:**
- `NegConstantes` (707 líneas) es en realidad documentación disfrazada de código — constantes sin contexto
- Comentarios de código muerto: métodos enteros comentados (ej: `NegComisiones` con lógica comentada)
- `SerTraerImagen` tiene el código EJB comentado en vez de eliminado

**Evidencia:**
```java
// SerTraerImagen.java — código muerto comentado
// objImagen = new plurione.ejb.AccesoEJB().inicializaEjbDocumentos().traerImagen(idImagen);
```

---

## 6. Formato Consistente

### Evaluación: Parcial

**Cumple:**
- La convención de nombres es relativamente consistente (prefijos Mbd, Ejb, Obj, Neg, Dat)
- La estructura de paquetes es consistente

**No cumple:**
- Mezcla de español e inglés en nombres: `getConexion()` vs `getInitialContext()`, `buscaParticipante()` vs `create()`
- Inconsistencia en tipos: `DatPrestamo` usa `String` para campos numéricos mientras `ObjPrestamo` usa `double`
- Inconsistencia en manejo de excepciones: algunos métodos declaran `throws`, otros usan try/catch con `printStackTrace()`
- Mezcla de `Statement` y `PreparedStatement` sin criterio consistente

---

## 7. Manejo de Errores Apropiado

### Evaluación: No cumple

**No cumple:**
- Patrón universal: `catch(Exception e) { e.printStackTrace(); }` — sin re-throw, sin wrapping, sin logging framework
- `AccesoEJB` retorna `null` en caso de error — los callers rara vez verifican null
- No hay excepciones custom — todo se propaga como `SQLException`, `NamingException`, `RemoteException`
- `NegJWT.decodeJWT()` no maneja `ExpiredJwtException` ni `SignatureException`
- Validaciones retornan Strings HTML (`"El login es requerido <BR>"`) en vez de excepciones estructuradas
- `Mbd` cierra conexiones en `returnConexion()` pero no usa try-with-resources ni finally consistente

**Evidencia:**
```java
// Patrón universal en todo el proyecto
catch(Exception e){
    e.printStackTrace();  // Console output, no logging framework
}
return null;  // Caller rara vez verifica null
```

---

## 8. Tests Existentes y Relevantes

### Evaluación: No cumple

**No cumple:**
- Existen 0 archivos de test en todo el proyecto
- `junit-4.11.jar` está en la carpeta `jars/` pero no se usa
- No hay `src/test/` en ningún módulo
- No hay configuración de test en `build.xml`
- No hay tests de integración, unitarios, ni de ningún tipo

---

## Resumen de Evaluación Clean Code

| Principio | Evaluación | Severidad |
|-----------|-----------|-----------|
| Nombres significativos | Parcial | Media |
| Funciones pequeñas | No cumple | Crítica |
| Sin efectos secundarios | No cumple | Crítica |
| DRY | No cumple | Alta |
| Comentarios necesarios | Parcial | Baja |
| Formato consistente | Parcial | Media |
| Manejo de errores | No cumple | Crítica |
| Tests existentes | No cumple | Crítica |

**Deuda técnica estimada:** Alta — el código funciona pero es extremadamente difícil de mantener, probar y extender sin refactorización significativa.