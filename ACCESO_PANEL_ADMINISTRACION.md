# 🎯 Acceso al Panel de Administración del Sistema

## Cómo Acceder y Verificar el Sistema

---

## 📍 Acceso Rápido

### Paso 1: Iniciar la Aplicación
```bash
# Si usas Docker (recomendado)
docker-compose up -d

# O si ejecutas localmente
npm run dev
```

### Paso 2: Iniciar Sesión
1. Abre tu navegador en `http://localhost:5173`
2. Inicia sesión con tus credenciales
   - O crea una nueva cuenta si es primera vez

### Paso 3: Acceder al Panel de Administración
**Opción 1 (Recomendada):**
- En la barra lateral izquierda, haz clic en **"Sistema"** (ícono de engranaje ⚙️)

**Opción 2:**
- Navega directamente a: `http://localhost:5173/system-admin`

---

## 🔍 Qué Verás en el Panel

### Tarjetas de Estado (Parte Superior)
1. **WebSocket** - Estado de conexión en tiempo real
   - ✅ "Connected" = Todo OK
   - ❌ "Disconnected" = Problema de conexión

2. **Event Bus** - Métricas del sistema Pub/Sub
   - Muestra eventos publicados y entregados

3. **Proyectos en KV** - Proyectos almacenados
   - Cuenta total de proyectos en la base de datos

4. **Notificaciones** - Historial de notificaciones
   - Total de notificaciones recibidas

### Pestañas Principales

**🖥️ Microservicios**
- Estado de salud de los 5 microservicios
- Todos deben mostrar estado "Saludable" (verde)

**⚡ Event Bus**
- Métricas detalladas del Patrón Pub/Sub
- Botón "Enviar Evento de Prueba" para probar el sistema

**💾 Almacenamiento**
- Lista completa de proyectos guardados en KV Store
- Muestra ID, nombre, descripción, fechas

**🔔 Notificaciones**
- Historial de todas las notificaciones recibidas
- Muestra tipo de evento, datos, timestamp

---

## 🧪 Prueba Rápida del Sistema

### Test 1: Verificar WebSocket
1. Abre el Panel de Administración
2. Verifica que la tarjeta "WebSocket" muestre "Connected"
3. ✅ Si está conectado, las notificaciones funcionan

### Test 2: Enviar Evento de Prueba
1. Ve a la pestaña "Event Bus"
2. Haz clic en **"Enviar Evento de Prueba"**
3. Observa:
   - Toast notification aparece
   - "Total Publicados" incrementa
   - Notificación aparece en el panel de notificaciones (🔔)

### Test 3: Crear Proyecto y Recibir Notificación
1. Mantén abierto el panel de notificaciones (🔔)
2. Ve a "Proyectos" → "Nuevo Proyecto"
3. Crea un proyecto
4. Observa:
   - Notificación instantánea: "Nuevo proyecto creado: [Nombre]"
   - Proyecto aparece en pestaña "Almacenamiento"
   - Métricas del Event Bus se actualizan

### Test 4: Verificar Almacenamiento
1. Ve a la pestaña "Almacenamiento"
2. Verifica que todos tus proyectos creados estén listados
3. Cada proyecto debe mostrar:
   - Nombre y descripción
   - ID único
   - Fechas de creación y actualización

---

## ✅ Sistema Funcionando Correctamente

Un sistema saludable debe mostrar:

✅ **WebSocket:** Estado "Connected" (verde)
✅ **Microservicios:** Todos en estado "Saludable"
✅ **Event Bus:** Eventos se publican y entregan
✅ **Almacenamiento:** Proyectos persisten en KV Store
✅ **Notificaciones:** Se reciben en tiempo real

---

## 📊 Indicadores Visuales

### WebSocket Conectado
```
┌─────────────────────┐
│ WebSocket       🌐  │
│ Connected           │
│ Notificaciones en   │
│ tiempo real         │
└─────────────────────┘
```

### Event Bus Activo
```
┌─────────────────────┐
│ Event Bus       ⚡  │
│ 25                  │
│ Eventos publicados  │
└─────────────────────┘
```

### Proyectos Almacenados
```
┌─────────────────────┐
│ Proyectos en KV 💾 │
│ 8                   │
│ Almacenados en BD   │
└─────────────────────┘
```

---

## 🔧 Solución Rápida de Problemas

### WebSocket Desconectado
**Solución:**
1. Refresca la página (F5)
2. Si persiste, verifica que Docker esté corriendo
3. Revisa la consola del navegador (F12) para errores

### No se reciben notificaciones
**Solución:**
1. Verifica que WebSocket esté conectado
2. Envía un evento de prueba desde el Panel
3. Revisa la pestaña "Notificaciones" en el Panel

### Proyectos no aparecen en Almacenamiento
**Solución:**
1. Haz clic en "Actualizar" en el Panel de Administración
2. Verifica que estés autenticado correctamente
3. Revisa el estado del servicio de proyectos

---

## 📖 Documentación Adicional

- **Guía Completa de Verificación:** `/docs/GUIA_VERIFICACION_SISTEMA_COMPLETO.md`
- **Ubicación de Componentes:** `/docs/UBICACION_COMPONENTES_CLAVE.md`
- **Arquitectura Pub/Sub:** `/docs/ARQUITECTURA_PUBSUB_WEBSOCKETS.md`

---

## 🎓 Para el Reporte Académico

### Capturas de Pantalla Recomendadas

1. **Panel de Administración - Vista General**
   - Muestra las 4 tarjetas de estado
   - WebSocket conectado
   - Métricas activas

2. **Pestaña de Microservicios**
   - Todos los servicios en estado "Saludable"

3. **Pestaña de Event Bus**
   - Métricas con números > 0
   - Evento de prueba exitoso

4. **Pestaña de Almacenamiento**
   - Lista de proyectos guardados en KV Store

5. **Notificación en Tiempo Real**
   - Panel de notificaciones abierto
   - Notificación recién recibida

### Evidencia de Funcionamiento

**Para demostrar el Patrón Pub/Sub:**
- Captura de métricas del Event Bus con eventos publicados y entregados
- Captura de notificación recibida en tiempo real

**Para demostrar WebSockets:**
- Captura del indicador "Connected" en verde
- Captura de notificación instantánea al crear proyecto

**Para demostrar Almacenamiento:**
- Captura de proyectos en la pestaña "Almacenamiento"
- Mostrar ID, fechas, y persistencia de datos

---

## 🎬 Para el Video de Presentación

### Secuencia Sugerida (2-3 minutos)

1. **Introducción (15 seg)**
   - "Este es el Panel de Administración del Sistema"
   - Mostrar vista general

2. **WebSocket y Notificaciones en Tiempo Real (30 seg)**
   - Mostrar estado conectado
   - Enviar evento de prueba
   - Mostrar notificación recibida instantáneamente

3. **Event Bus (Pub/Sub) (30 seg)**
   - Explicar las métricas
   - Mostrar eventos publicados y entregados
   - Destacar el patrón Pub/Sub

4. **Almacenamiento (KV Store) (30 seg)**
   - Abrir pestaña de Almacenamiento
   - Mostrar proyectos guardados
   - Crear nuevo proyecto y mostrar que se guarda

5. **Microservicios (15 seg)**
   - Mostrar los 5 servicios en estado saludable
   - Explicar la arquitectura independiente

6. **Demostración en Vivo (30 seg)**
   - Crear un proyecto
   - Mostrar notificación en tiempo real
   - Verificar en panel que se guardó

---

## 🚀 Inicio Rápido

```bash
# 1. Iniciar el sistema
docker-compose up -d

# 2. Abrir navegador
http://localhost:5173

# 3. Iniciar sesión

# 4. Ir a "Sistema" en la barra lateral

# 5. ¡Listo! Ya estás en el Panel de Administración
```

---

**¡Ahora tienes acceso completo a todo el monitoreo del sistema!** 🎉

Desde este panel puedes verificar y demostrar:
- ✅ Notificaciones en tiempo real con WebSockets
- ✅ Patrón Pub/Sub con Event Bus centralizado
- ✅ Almacenamiento persistente en KV Store
- ✅ Arquitectura de microservicios
- ✅ Estado de salud de todos los servicios

**Última actualización:** 9 de febrero de 2026
