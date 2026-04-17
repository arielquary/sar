# RESUMEN_REPOSITORIO.md

**Proyecto:** PluriOne (vitalis-master)
**Tecnologías:** Java EE 1.3 / EJB 2.x, JSP 1.2, JDBC, Apache Ant, NetBeans
**Fecha:** 2026-04-17

---

## Vista General

PluriOne es un sistema de gestión de fondos de ahorro y préstamos (caja de ahorro, fondos de administración, pensiones) construido con tecnología Java EE 1.3 (~2001-2003). El sistema maneja aportaciones, préstamos, retiros, liquidaciones, intereses, prepagos y gestión de participantes/beneficiarios para múltiples tipos de plan (FA, PP, Pensiones, CA).

## Estructura del Repositorio

```
vitalis-master/
├── build.xml                          # Build Ant (EAR)
├── nbproject/                         # Configuración NetBeans
├── jars/                              # 12 JARs externos (dependencias)
├── src/conf/                          # Descriptores EAR (application.xml)
├── ModuloEJBPluriOne/                 # Módulo EJB (295 archivos .java)
│   └── src/java/plurione/
│       ├── dat/    (14 archivos)      # Data Transfer Objects
│       ├── ejb/    (133 archivos)     # Session Beans EJB 2.x
│       ├── mbd/    (50 archivos)      # Acceso a BD (JDBC crudo)
│       ├── neg/    (14 archivos)      # Lógica de negocio (EJB)
│       ├── obj/    (83 archivos)      # Objetos de dominio (anémicos)
│       └── pro/    (1 archivo)        # Propiedades
├── ModuloWARPluriOne/                 # Módulo WAR (633 JSPs + 46 .java)
│   └── src/java/plurione/
│       ├── neg/    (41 archivos)      # Delegados de negocio (WAR)
│       └── ser/    (5 archivos)       # Servlets
│   └── web/                           # 633 JSPs + CSS + JS
├── README.md
├── VERIFICACION_CODIGO_FUENTE.md
└── plan-integracion-login.md
```

## Métricas

| Métrica | Valor |
|---------|-------|
| Archivos Java (EJB) | 295 |
| Archivos Java (WAR) | 46 |
| Total archivos Java | 341 |
| Archivos JSP | 633 |
| Session Beans EJB | 44 |
| Clases DAO (Mbd) | ~45 |
| Objetos de dominio (Obj) | 83 |
| DTOs (Dat) | 14 |
| Delegados negocio (neg EJB) | 14 |
| Delegados negocio (neg WAR) | 41 |
| Servlets | 5 |
| Archivos de prueba | 0 |
| Líneas estimadas (Java) | ~50,000+ |
| Líneas estimadas (JSP) | ~100,000+ |

## Tecnologías Detectadas

| Categoría | Tecnología | Versión/Especificación |
|-----------|-----------|----------------------|
| Lenguaje | Java | ~1.4-1.8 (mixto) |
| Arquitectura | Java EE (J2EE) | 1.3 / Servlet 2.3 / EJB 2.x |
| Build | Apache Ant | N/A |
| IDE | NetBeans | Generado por NetBeans |
| Persistencia | JDBC crudo | Sin ORM |
| Vista | JSP con scriptlets | Sin framework MVC |
| Autenticación | JWT + sesión HTTP | jjwt-0.9.1 |
| PDF | PD4ML | N/A |
| Mail | JavaMail | N/A |
| Servidores App | GlassFish/Sun, JBoss, WebLogic | Multi-despliegue |
| Web Services | Apache Axis 1.4 | SOAP |
| Carga de archivos | O'Reilly cos.jar | N/A |

## Paquetes y su Rol

| Paquete | Módulo | Rol | Archivos |
|---------|--------|-----|----------|
| `plurione.obj` | EJB | Objetos de dominio (anémicos) | 83 |
| `plurione.dat` | EJB | Data Transfer Objects | 14 |
| `plurione.ejb` | EJB | Session Beans (Bean+Home+Remote) | 133 |
| `plurione.mbd` | EJB | Acceso a datos (JDBC) | 50 |
| `plurione.neg` | EJB | Utilidades de negocio | 14 |
| `plurione.pro` | EJB | Propiedades | 1 |
| `plurione.neg` | WAR | Delegados de negocio web | 41 |
| `plurione.ser` | WAR | Servlets | 5 |

## Dependencias Externas (JARs)

| JAR | Propósito |
|-----|-----------|
| `activation.jar` | JavaBeans Activation Framework |
| `axis-1.4.jar` | Apache Axis (SOAP Web Services) |
| `commons-discovery-0.4.jar` | Service discovery (Axis dependency) |
| `commons-logging-1.1.1.jar` | Logging abstraction |
| `cos.jar` | O'Reilly Servlet File Upload |
| `java-jwt-3.9.0.jar` | Auth0 JWT library |
| `jjwt-0.9.1.jar` | JSON Web Token |
| `junit-4.11.jar` | Testing (sin tests en el proyecto) |
| `mail.jar` | JavaMail API |
| `pd4ml.jar` + `pd4ml_tl.jar` | PDF generation from HTML |
| `ss_css2.jar` | CSS parser (PD4ML dependency) |

## Hallazgos Críticos Iniciales

1. **Sin pruebas automatizadas** — junit-4.11.jar está incluido pero no hay archivos de test
2. **EJB 2.x legacy** — Arquitectura de 2001-2003, sin anotaciones, sin inyección de dependencias
3. **SQL injection** — Múltiples archivos usan concatenación de strings en queries SQL
4. **Modelo anémico** — Los 83 objetos de dominio son solo getters/setters sin lógica
5. **JSP con scriptlets** — 633 JSPs con lógica Java embebida directamente
6. **Sin framework MVC** — Las JSPs acceden directamente a EJBs
7. **Clave JWT hardcodeada** — Secreto JWT en código fuente