# ARQUITECTURA.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP, JDBC
**Fecha:** 2026-04-17

---

## Arquitectura Actual

### Vista General

```
┌─────────────────────────────────────────────────────┐
│                   NAVEGADOR WEB                      │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP
┌──────────────────────▼──────────────────────────────┐
│               MÓDULO WAR (PluriOne)                  │
│                                                       │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ 633 JSPs │  │ 41 Neg (WAR) │  │ 5 Servlets     │  │
│  │(scriptlet)│  │(delegados)   │  │(archivos)      │  │
│  └────┬─────┘  └──────┬───────┘  └───────┬───────┘  │
│       │               │                   │          │
│       │    ┌──────────▼──────────┐         │          │
│       └────►│   AccesoEJB        │◄────────┘          │
│            │ (Service Locator)  │                    │
│            │   JNDI Lookup      │                    │
│            └──────────┬──────────┘                    │
└───────────────────────┼──────────────────────────────┘
                        │ RMI/IIOP
┌───────────────────────▼──────────────────────────────┐
│              MÓDULO EJB (PluriOne)                     │
│                                                        │
│  ┌─────────────────┐    ┌────────────────────────┐    │
│  │ 44 EJB Session  │    │   Service Locator     │    │
│  │ Beans (Bean +   │◄───│   (AccesoEJB)         │    │
│  │ Home + Remote)  │    │                        │    │
│  └────────┬────────┘    └────────────────────────┘    │
│           │ extends (herencia)                          │
│  ┌────────▼────────┐    ┌──────────────────────┐     │
│  │  45 Mbd (DAO)    │    │  Neg (utilidades)    │     │
│  │ JDBC crudo       │    │  NegPrestamos, etc.  │     │
│  │ SQL embebido     │    │  Cripto, Herram.*    │     │
│  └────────┬────────┘    └──────────────────────┘     │
│           │                                            │
│  ┌────────▼────────┐    ┌──────────────────────┐     │
│  │ 83 Obj (anémicos)│    │  14 Dat (DTOs)       │     │
│  │ Getters/Setters  │    │  Getters/Setters     │     │
│  └─────────────────┘    └──────────────────────┘     │
└───────────────────────┬────────────────────────────────┘
                        │ JDBC (DataSource JNDI)
                ┌───────▼────────┐
                │  BASE DE DATOS  │
                └────────────────┘
```

### Flujo de una Petición Típica

```
1. Usuario → Navegador → JSP (scriptlet)
2. JSP instancia: new AccesoEJB().inicializaEjbXxx()
3. AccesoEJB hace JNDI lookup → Home.create() → Remote
4. JSP llama Remote.metodo() → RMI → EJB Bean
5. EJB Bean hereda de MbdXxx → método está en Mbd
6. MbdXxx obtiene conexión: getConexion() → DataSource JNDI
7. MbdXxx ejecuta SQL → mapea ResultSet a ObjXxx
8. ObjXxx se serializa → viaje RMI de vuelta → JSP
9. JSP genera HTML con <%= obj.getCampo() %>
```

## Capas Arquitectónicas

### Capa de Presentación (WAR)

**Componentes:**
- 633 archivos JSP con scriptlets Java embebidos
- 5 servlets (ArchivoSeleccionado, DownloadServlet, SerTraerImagen, GenerarEstadoDeCuentaEmpresaFA_2CSV, EjecucionesRunnable)
- 41 clases `Neg*` como delegados de negocio
- Bibliotecas JS/CSS: jQuery, Bootstrap, DataTables, Chart.js, Morris, etc.

**Patrón:** Model 1 (JSP directa) — sin MVC, sin controlador frontal, sin framework web.

**Problemas:**
- JSPs contienen lógica de negocio directamente (llamadas EJB, cálculos, validaciones)
- No hay separación entre vista y controlador
- Autenticación por inclusión JSP (`validaSession.jsp`), no por filtro servlet
- La capa `Neg*` del WAR no es un fachada real — las JSPs la bypassan y acceden a EJBs directamente

### Capa de Aplicación (EJB Session Beans)

**Componentes:**
- 44 Session Beans (EJB 2.x: Bean + Home + Remote)
- Patrón: cada Bean **hereda** de su Mbd (DAO) correspondiente
- Service Locator: `AccesoEJB` con ~30 métodos `inicializaEjb*()`

**Problemas:**
- Los EJB beans son cáscaras vacías — toda la lógica está en los DAOs
- Herencia en vez de composición (anti-patrón)
- Los Remote interfaces exponen la API completa del DAO sin fachada
- AccesoEJB se instancia en cada llamada (no hay cache/singleton)
- Excepciones de infraestructura (`SQLException`, `NamingException`, `RemoteException`) se propagan a la presentación

### Capa de Dominio (Obj + Dat + Neg)

**Componentes:**
- 83 clases `Obj*`: objetos de dominio anémicos (solo getters/setters)
- 14 clases `Dat*`: DTOs anémicos (indistinguibles de Obj*)
- 14 clases `Neg*`: utilidades con lógica de negocio

**Problemas:**
- Modelo anémico total: los objetos de dominio no tienen comportamiento
- La lógica de negocio está dispersa en Mbd (DAO), Neg (utilidades), y JSP (vista)
- `NegPrestamos` (868 líneas) mezcla cálculos financieros con llamadas EJB
- `NegConstantes` (707 líneas) codifica conocimiento de dominio como constantes mágicas
- Hashtable con claves numéricas (`parametros.get("34")`) para configuración

### Capa de Infraestructura (Mbd + JDBC)

**Componentes:**
- Clase base `Mbd.java`: gestión de conexiones JDBC vía JNDI DataSource
- ~45 clases `MbdXxx`: acceso a BD con SQL embebido
- Pool de conexiones casero: List estática con límite de 200 conexiones
- Thread `Limpiador`: cierra conexiones inactivas cada 9 horas

**Problemas:**
- SQL embebido con concatenación de strings (riesgo de inyección SQL)
- Mapeo manual ResultSet → Obj* (sin ORM, sin mapeo automático)
- Gestión de conexiones casera sin pool profesional (HikariCP, c3p0)
- Lógica de negocio en la capa de datos (`MbdPrestamos.insertarPrestamosEnMovimientos`: 150+ líneas)
- Mezcla de PreparedStatement y Statement crudo en la misma clase
- Dos patrones de invocación cruzada: `new MbdXxx()` (local) y `new AccesoEJB().inicializaEjbXxx()` (RMI)

## Mapa de Dependencias

```
WAR (JSP) ──► AccesoEJB ──► EJB Remote ──► EJB Bean ──► Mbd (DAO) ──► BD
  │                                            │
  │                                            └──► hereda de Mbd
  │
  ├──► Neg* (WAR) ──► AccesoEJB ──► EJB Remote
  │
  └──► AccesoEJB directo ──► EJB Remote (bypass de Neg*)

EJB Bean extends MbdXxx ──► Obj* (dominio anémico)

MbdXxx ──► new MbdYyy() (instanciación directa)
        ──► new AccesoEJB().inicializaEjbZzz() (RMI a sí mismo)
        ──► Obj* (dominio anémico)

Neg* (EJB) ──► AccesoEJB ──► EJB Remote
           ──► Obj* (dominio anémico)
           ──► Dat* (DTOs)
```

## Violaciones de Capas

| Violación | Descripción | Severidad |
|-----------|-------------|-----------|
| Presentación → Datos | JSPs llaman directamente a EJBs (DAO) | Crítica |
| Presentación → Dominio | JSPs instancian y manipulan Obj* directamente | Alta |
| Aplicación → Datos | EJB Bean hereda de DAO (composición invertida) | Crítica |
| Datos → Dominio | Mbd crea y manipula objetos de dominio | Media |
| Datos → Aplicación | Mbd instancia otros Mbd y EJBs para lógica de negocio | Crítica |
| Aplicación → Infraestructura | NegPrestamos mezcla cálculos con JNDI lookups | Alta |