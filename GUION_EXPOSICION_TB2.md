# Guion de Exposición Final (TB2) — RouteGuard

**Curso:** `1ACC0238` Aplicaciones Para Dispositivos Móviles (NRC `4945`)  
**Docente:** Jorge Luis Mayta Guillermo  
**Fecha:** 2 de diciembre de 2026 · **Duración máxima:** `30 minutos`  
**Material de apoyo:** [RouteGuard_Exposicion_TB2.pptx](RouteGuard_Exposicion_TB2.pptx) (`12` diapositivas)

---

## Preparación previa (2 minutos antes de empezar)
1. **Despertar el backend en Render (clave para evitar esperas en la demo):** abrir en el navegador `https://routeguard-web-services.onrender.com/health` o iniciar sesión una vez en el emulador antes de su turno, así responde instantáneamente y no cae en modo demo offline.
2. **Tener listos los dos emuladores en la Mac del salón:**
   - **Android Emulator** con `routeguard-native-app` instalado (sesión limpia en Login).
   - **iOS Simulator** corriendo `routeguard-cross-app` (`flutter run`).
3. **Credenciales de acceso rápido en pantalla de Login:**
   - **Apoderado:** `parent@routeguard.pe` / `parent123`
   - **Conductor:** `driver@routeguard.pe` / `driver123`
   - **Administrador:** `admin@routeguard.pe` / `admin123`

---

## Reparto de tiempos y expositores (`22:00` exposición + `08:00` setup/preguntas = `30 min` de bloque)

> **Importante:** El comunicado asigna bloques totales de `30 min` (`12:15–12:45`, `12:45–1:15`, etc.), pero ese tiempo **incluye cambio de turno/abrir emuladores (~2–3 min) y preguntas del docente (~5–6 min)**. Practiquen para terminar presentación + demos en **`22 minutos`**, así nunca los cortan antes de las Conclusiones.

| Bloque | Diapositivas | Responsable sugerido | Tiempo meta |
|---|---|---|---|
| **1. Portada, Problema, Lean UX y Segmentos** | Slides `1–4` | **Marcelo Pareja** | `04:00 min` (`00:00 – 04:00`) |
| **2. Arquitectura C4 y Arquitectura Móvil** | Slides `5–8` | **Mathias De la Cruz** | `04:30 min` (`04:00 – 08:30`) |
| **3. Demo en Vivo 1: Android Nativo** | Slide `9` + Emulador Android | **Jhony Francia** | `06:00 min` (`08:30 – 14:30`) |
| **4. Demo en Vivo 2: Flutter en iOS** | Slide `10` + Simulador iOS | **Nickolas Ramirez** | `05:30 min` (`14:30 – 20:00`) |
| **5. Validación y Conclusiones** | Slides `11–12` | **Marcelo / Todos** | `02:00 min` (`20:00 – 22:00`) |
| **6. Setup de emuladores + Preguntas del docente** | — | **Todo el equipo** | `08:00 min` (margen del bloque de `30 min`) |

*(Nota: pueden intercambiar expositores si prefieren, manteniendo el tope de tiempo por bloque).*

---

## Bloque 1 · Portada, Problema, Lean UX y Segmentos (`00:00 – 04:00`) — **Marcelo**

### Slide 1 — Portada e Integrantes (`0:45 min`)
> *"Buenas tardes, profesor Jorge Luis Mayta y compañeros. Somos el equipo **RouteGolem**, conformado por Mathias De la Cruz, Jhony Francia, Nickolas Ramirez y quien les habla, Marcelo Pareja. Hoy presentamos **RouteGuard**, nuestra plataforma móvil SaaS para el monitoreo GPS en tiempo real y gestión segura del transporte escolar."*

### Slide 2 — Problema Identificado (`1:30 min`)
> *"Actualmente, el transporte escolar privado en Lima Metropolitana se coordina casi por completo de forma informal: llamadas telefónicas y grupos de WhatsApp durante los horarios pico de 6 a 8 de la mañana y de 1:30 a 4 de la tarde. Esto impacta a tres actores:*  
> *1. **Padres de familia**, que sienten ansiedad diaria al no saber dónde está el vehículo ni si su hijo abordó.*  
> *2. **Conductores escolares**, que sufren distracción y sobrecarga operativa al responder mensajes mientras manejan —la literatura científica demuestra que interactuar con el celular al volante multiplica aproximadamente por 4 el riesgo de colisión (Redelmeier & Tibshirani, 1997; Dingus et al., 2016).*  
> *3. **Administradores de flotas**, sin trazabilidad ni historial operativo.*  
> *La magnitud en Lima es enorme: según el Censo Educativo del MINEDU (2023), hay cerca de 1.9 millones de estudiantes y el 74 % asiste a colegios privados sin flota propia; al mismo tiempo, la ATU (2024) reportó una caída del 25 % en movilidades formalmente autorizadas en un solo año."*

### Slide 3 — Solución Propuesta: Lean UX Canvas (`1:45 min`)
> *"Para diseñar la solución aplicamos **Lean UX**, resumido en los 8 bloques del Canvas:*  
> - *Buscamos resultados medibles (**Business Outcomes**): que el 70 % de administradores migre del plan Básico a Intermedio o Completo en 3 meses, reducir en 15 % el tiempo promedio en paraderos y superar el 85 % de retención.*  
> - *Definimos tres usuarios (**Administrador, Conductor y Padre**) con beneficios validados desde nuestras entrevistas: conducción enfocada sin celular para el transportista y tranquilidad proactiva para la familia.*  
> - *Nuestra solución integra una app móvil operativa con GPS en segundo plano, checklist a un toque y modo offline, alertas push y geocercas, más un botón rápido de incidencias.*  
> - *Nuestra hipótesis más riesgosa (**Riskiest Assumption**) era validar si el administrador estaría dispuesto a pagar una suscripción mensual (S/ 9.99 a S/ 49.99), por lo que diseñamos entrevistas con prototipos interactivos antes de escalar."*

### Slide 4 — Segmentos Objetivos (`1:30 min`)
> *"El ecosistema atiende a dos segmentos interdependientes:*  
> - ***Segmento 1 — Transportistas Escolares (Admin y Conductores):** microempresarios o pequeñas flotas de 2 a 5 minivans en Lima (NSE B, C y D), que pasan de 4 a 6 horas diarias al volante. Como tienen alfabetización digital básica-intermedia y atraviesan zonas sin señal móvil, diseñamos la app como un asistente silencioso con botones grandes y soporte offline.*  
> - ***Segmento 2 — Padres de Familia (y cuidadores autorizados):** de 28 a 50 años (NSE A, B y C+) con hijos en inicial o primaria privada; trabajan mientras los niños viajan y prefieren consumo pasivo mediante notificaciones push automáticas y trazabilidad de vehículo y conductor."*

---

## Bloque 2 · Arquitectura C4 y Arquitectura Móvil (`04:00 – 08:30`) — **Mathias**

### Slide 5 — Arquitectura C4: Nivel 1 Contexto (`1:15 min`)
> *"Pasando a la arquitectura, en el **Diagrama de Contexto (C4 Nivel 1)** ubicamos a RouteGuard en el centro conectando a nuestros tres roles humanos —**School Admin, Driver y Parent**— y apoyándose en cuatro sistemas externos clave: **Mapbox / OSRM** para mapas y rutas viales, **Firebase Cloud Messaging** para notificaciones push, **Stripe** para suscripciones SaaS, y **RabbitMQ** como broker de mensajería asíncrona."*

### Slide 6 — Arquitectura C4: Nivel 2 Contenedores (`1:30 min`)
> *"En el **Nivel 2 (Contenedores)** descomponemos la plataforma en sus unidades desplegables reales:*  
> - *Un **Backend REST API** en C# `.NET 10` con enfoque Domain-Driven Design (6 Bounded Contexts y 83 rutas OpenAPI 3.0) desplegado en **Render Cloud**.*  
> - *Persistencia principal en **PostgreSQL gestionado en Aiven** y mensajería desacoplada sobre **RabbitMQ (CloudAMQP)** para que la telemetría GPS en vivo no compita con el envío de alertas push.*  
> - *Y en el cliente: una **Landing Page**, nuestra aplicación **Android Nativa en Kotlin** y la aplicación **Flutter multiplataforma**."*

### Slide 7 — Arquitectura Móvil Empleada (`2:00 min`)
> *"Para los clientes móviles adoptamos la arquitectura más adecuada para cada stack, garantizando paridad funcional:*  
> - *En **Android Nativo (`routeguard-native-app`)** aplicamos **Bounded Contexts DDD + MVVM + Clean Layers** (`domain`, `application`, `infrastructure`, `presentation`) distribuidos en 6 módulos (`identityaccessmanagement`, `fleetroutemanagement`, `tripexecutionmonitoring`, `notificationscommunication`, `stakeholderassetmanagement` y `subscriptionplanmanagement`), usando **Jetpack Compose (Material 3)**, **Hilt** para inyección de dependencias, **Retrofit**, **Mapbox SDK** y **Room DB v2** para persistencia offline-first.*  
> - *En **Flutter (`routeguard-cross-app`)** aplicamos arquitectura **Feature-First** (`core/` transversal y 9 módulos en `features/*`), con persistencia dual aislada por usuario (**SharedPreferences + sqflite**), renderizado de mapas con **`flutter_map` (OpenStreetMap)** y nuestro **`RoadRoutingService`** que consulta OSRM con servidor de respaldo para trazar rutas por calles.*  
> - *Complementamos con la inicialización nativa en iOS (**SwiftUI + SwiftData + MKDirections**) y automatización CI/CD con GitHub Actions hacia **Firebase App Distribution**."*

### Slide 8 — Componentes Móviles C4 Nivel 3 y Flujo Offline-First (`1:15 min`)
> *"En el **Nivel 3 (Componentes)** vemos cómo cada módulo móvil consume la API compartida de forma desacoplada. Quiero resaltar el **flujo crítico Offline-First (`US-06`)**: cuando el conductor marca que un alumno abordó en una zona sin cobertura celular, el evento se guarda inmediatamente en **Room v2** (Android) o **sqflite** (Flutter) con bandera `pendingSync = 1`, y apenas regresa la conectividad `syncOfflineRecords()` lo sincroniza silenciosamente en segundo plano sin que el conductor tenga que soltar el volante."*

---

## Bloque 3 · Demo en Vivo 1: Android Nativo (`08:30 – 14:30`) — **Jhony**

*(Slide 9 proyectada brevemente o directo en el Emulador Android; ir narrando cada paso mientras se ejecuta).*

1. **Login y Seguridad (`0:45 min`):**
   - Mostrar Login (`parent@routeguard.pe` o botón de acceso). Mostrar enlace *¿Olvidaste tu contraseña?* (`Hallazgo #2`) y modal de registro con check obligatorio de *Términos y Condiciones* (`Hallazgo #1`).
   - Iniciar sesión como **Conductor** (`driver@routeguard.pe` / `driver123`).
2. **Vista Operativa Conductor (`2:30 min`):**
   - Señalar el **mapa Mapbox** con las 3 paradas trazadas y leyenda (`Vehículo`, `Próx. parada`, `Pendiente`, `Visitada`).
   - Tocar **"Subió"** en un alumno (`checklist a 1 toque`), mostrar el progreso en la barra y explicar que funciona aunque se pierda internet (`Room v2`).
   - Abrir **Reportar Incidencia / Bloqueo de vía (`US-29`)**, mostrar **Anuncios del Conductor (`US-24`)**, abrir **Chat Interno (`US-30`)** y abrir **Reporte de Asistencia CSV (`US-17`)**.
   - Mostrar botón **"Llegada al colegio (Descenso general)"** nacido del feedback de validación (`V-05`).
3. **Cambio rápido a Rol Padre y Mi Perfil (`2:15 min`):**
   - Ir a **Perfil** $\rightarrow$ mostrar cambio de rol (o reloguear como `parent@routeguard.pe`), explicar que **"Salir" fue retirado de la barra inferior** y protegido con diálogo de confirmación (`Hallazgo #4`).
   - En **Seguimiento en Vivo (Padre)**: mostrar ficha vehicular con **SOAT Vigente y Licencia A-IIIa (`US-12`)**, botón **Llamar al conductor (`V-03`)**, y explicar la alerta roja de GPS desactualizado (`Hallazgo #8`) y la pestaña de **Alertas** con filtros.
   - En **Mi Perfil**: cambiar idioma **ES $\leftrightarrow$ EN** en vivo y mostrar **Cuidadores Autorizados (Red Familiar, `V-01`)**.
4. **Cierre breve de demo (`0:30 min`):**
   - Destacar que toda esta data viene sincronizada desde Render + PostgreSQL en Aiven.

---

## Bloque 4 · Demo en Vivo 2: Flutter en iOS (`14:30 – 20:00`) — **Nickolas**

*(Slide 10 / Simulador iOS corriendo `routeguard-cross-app`).*

1. **Acceso Multi-Rol y Asistente (`0:45 min`):**
   - Mostrar pantalla de Login con **Acceso Rápido Demo (3 Roles: Apoderado, Conductor, Administrador)** y mencionar el tutorial interactivo con botón **"Omitir"** (`V-05`).
   - Entrar primero como **Administrador** (`admin@routeguard.pe`).
2. **Rol Administrador — 5 Destinos (`1:15 min`):**
   - Recorrer la barra inferior compacta (`Hallazgo F-#2`: 5 pestañas en Admin): **Personas** (conductores/padres/grupos con buscador), **Rutas** (detalle en mapa OSM), **En vivo** (monitor multi-bus y reporte CSV) y **Planes** (suscripciones).
3. **Rol Apoderado en Flutter (`2:15 min`):**
   - Cambiar a **Apoderado** (desde Login o Selector de Rol en Perfil):
   - Mostrar **Seguimiento en Vivo** sobre OpenStreetMap con **polilínea siguiendo las calles reales** (`RoadRoutingService` con OSRM + respaldo).
   - **Tocar la flecha / cabecera de la tarjeta blanca del conductor para colapsarla**, mostrando cómo se despeja el mapa completo mientras mantiene acceso rápido al conductor y teléfono, y volver a expandirla.
   - Abrir rápidamente: **Ver / Verificar Docs (SOAT)**, **Historial de Viajes (`US-15`) + Calificar Servicio 1–5 estrellas (`US-14`)**, **Reportar ausencia hoy (`US-09`)**, **Cambios y Reasignación (`US-27`/`US-28`)** y **Chat Interno (`US-30`)** mostrando los mensajes sincronizados del backend.
4. **Rol Conductor en Flutter + i18n (`1:15 min`):**
   - Cambiar a **Conductor**: mostrar paridad visual con Android Nativo (mapa OSM con ruta vial, barra de progreso `a bordo`, botones limpios sin redundancia en alumnos ya abordados `F-#3` y exportación CSV).
   - Ir a **Perfil** $\rightarrow$ cambiar idioma **Español $\leftrightarrow$ Inglés** reactivamente sin reiniciar la app.

---

## Bloque 5 · Validación y Conclusiones (`20:00 – 22:00`) — **Marcelo / Todos**

### Slide 11 — Validación, Heurísticas y Calidad Verificada (`1:00 min`)
> *"Para validar el producto realizamos 5 pruebas moderadas sincrónicas con usuarios reales (3 padres en Flutter y 2 conductores en Android Nativo). Obtuvimos un **TCR global del 100 %**, y siendo metodológicamente estrictos sin contar dos aclaraciones del moderador, un **TCR autónomo de 92.9 % en Padres y 88.9 % en Conductores**, con un promedio **SEQ de 6.93/7.0 y 6.78/7.0** respectivamente.*  
> *Además, subsanamos el **100 % de los hallazgos heurísticos** detectados en la auditoría RuwaLabs (**16 en Nativo y 3 en Flutter**) y cerramos TB2 con **109 pruebas automatizadas aprobadas** (**26** en Backend `.NET`, **27** en Android Nativo y **56** en Flutter), con CI/CD publicando directamente a **Firebase App Distribution**."*

### Slide 12 — Conclusiones (`1:00 min`)
> *"En conclusión, separamos con rigor lo verificado frente a lo proyectado: primero, confirmamos en descubrimiento que las llamadas y WhatsApp son un riesgo operativo real; segundo, entregamos y verificamos dos aplicaciones móviles con paridad funcional en las 30 historias de usuario, persistencia offline-first automática y despliegue vivo en la nube; y tercero, dejamos formalizado en el Anexo B el cuestionario **SUS completo de Brooke (1996)** para validar en un piloto productivo prolongado nuestras metas de negocio (-90 % llamadas de consulta y >85 % retención).*  
> *Muchas gracias por su atención. Quedamos atentos a sus preguntas."*

---

## Respuestas rápidas para preguntas probables del docente (`5:00 – 6:00 min` dentro del margen final)

*   **¿Por qué Android Nativo usa Mapbox y Flutter usa OpenStreetMap/OSRM?**  
    *"En Android Nativo integramos el SDK oficial de Mapbox; en Flutter usamos `flutter_map` con tiles de OpenStreetMap y un servicio `RoadRoutingService` que soporta Mapbox Directions si se inyecta token o OSRM con servidor de respaldo en producción abierta, evitando bloquear la compilación multiplataforma por llaves propietarias nativas."*
*   **¿Cómo manejan exactamente la falta de internet del conductor en ruta?**  
    *"Bajo arquitectura Offline-First: los abordajes y eventos se persisten localmente en Room DB v2 (Kotlin) y sqflite (Flutter) con flag de pendiente (`pendingSync`), y se sincronizan en lote automáticamente (`syncOfflineRecords`) apenas se detecta red o ping GPS activo."*
*   **¿Por qué los resultados de usabilidad distinguen el TCR autónomo del TCR global?**  
    *"Durante las sesiones AV2 hubo dos dudas puntuales del usuario donde intervino el moderador (identificar el ícono del bus en V-02 y el término Check-in en V-05). Para mantener rigor académico contabilizamos tanto el 100 % con guía mínima como el TCR estrictamente autónomo (92.9 % y 88.9 %), y ambos puntos se resolvieron en código (leyenda flotante y etiqueta 'Subió')."*
*   **¿Qué faltó o qué sigue después de TB2?**  
    *"Validar mediante un piloto prolongado con flotas reales los indicadores longitudinales (-90 % llamadas, retención >85 %), aplicar el SUS estándar completo de 10 ítems de Brooke (1996) y ejecutar una auditoría formal WCAG y pruebas de seguridad por penetración."*
