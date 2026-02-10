# 💬 Cómo Ver y Usar el Chat

## El chat SÍ está en tu aplicación

---

## 📍 Ubicación del Chat

### **El chat está DENTRO de cada proyecto individual**

No está en la barra lateral ni en el menú principal.

---

## 🎯 Cómo Acceder al Chat (3 pasos)

### Paso 1: Ir a Proyectos
```
http://localhost:5173/projects
```
O haz clic en "Proyectos" en la barra lateral izquierda.

### Paso 2: Abrir UN Proyecto
Haz clic en cualquier proyecto de la lista para abrirlo.

### Paso 3: Buscar el Botón de Chat
En la página de detalles del proyecto, busca en la **esquina inferior derecha** un **botón flotante redondo con un ícono de mensaje** 💬.

---

## 🔍 Descripción Visual

```
┌─────────────────────────────────────────────────────┐
│  ← Volver    Nombre del Proyecto                    │
│  Descripción del proyecto                           │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ To Do    │  │ In Prog  │  │ Done     │        │
│  │          │  │          │  │          │        │
│  │          │  │          │  │          │        │
│  └──────────┘  └──────────┘  └──────────┘        │
│                                                      │
│                                           ┌────┐    │
│                                           │ 💬 │ ← CHAT AQUÍ
│                                           └────┘    │
└─────────────────────────────────────────────────────┘
```

El botón está **fijo en la esquina inferior derecha** de la pantalla.

---

## 🖱️ Cómo Usar el Chat

### 1. Abrir el Chat
- Haz clic en el botón flotante 💬
- Se abrirá un panel de chat desde el lado derecho

### 2. Enviar Mensajes
- Escribe tu mensaje en el campo de texto en la parte inferior
- Presiona Enter o haz clic en el botón "Enviar"

### 3. Adjuntar Archivos
- Haz clic en el ícono de clip 📎
- Selecciona un archivo (imagen, PDF, documento, etc.)
- El archivo se subirá automáticamente
- Aparecerá un enlace de descarga en el mensaje

### 4. Cerrar el Chat
- Haz clic en la X en la esquina superior del panel de chat
- O haz clic nuevamente en el botón 💬

---

## 📂 Ubicación del Código

### Frontend
**Archivo:** `/src/app/components/ChatPanel.tsx`

**Integración:**
El chat está integrado en `/src/app/pages/ProjectDetails.tsx` en la **línea 507**:

```tsx
{/* Chat Panel - Floating */}
<ChatPanel projectId={id} projectName={project.name} />
```

### Backend
**Archivo:** `/supabase/functions/server/chat-service.tsx`

**Endpoints:**
- `GET /chat/:channelId/messages` - Obtener mensajes
- `POST /chat/:channelId/messages` - Enviar mensaje
- `POST /chat/upload` - Subir archivo
- `GET /chat/download/:fileId` - Descargar archivo

---

## ❓ Problemas Comunes

### "No veo el botón de chat"

**Posible causa:** No estás en la página de detalles de un proyecto.

**Solución:**
1. Asegúrate de estar en la URL: `http://localhost:5173/projects/[ID]`
2. NO en: `http://localhost:5173/projects` (lista de proyectos)

### "El botón de chat no aparece"

**Posible causa:** El componente ChatPanel tiene un error.

**Solución:**
1. Abre la consola del navegador (F12)
2. Busca errores en rojo
3. Si hay errores, compártelos para ayudarte a solucionarlos

### "No puedo enviar mensajes"

**Posible causa:** Problema de autenticación o conexión al servidor.

**Solución:**
1. Verifica que estés autenticado
2. Verifica que el servidor esté corriendo
3. Revisa la consola del navegador para errores

---

## 🧪 Prueba Rápida

### Instrucciones Paso a Paso:

1. **Inicia la aplicación:**
   ```bash
   npm run dev
   ```

2. **Abre tu navegador:**
   ```
   http://localhost:5173
   ```

3. **Inicia sesión**

4. **Ve a "Proyectos"** (barra lateral izquierda)

5. **Haz clic en cualquier proyecto** de la lista

6. **Busca el botón flotante 💬** en la esquina inferior derecha

7. **Haz clic en el botón**

8. **¡El chat se abrirá!**

9. **Escribe "Hola" y presiona Enter**

10. **Tu mensaje debería aparecer**

---

## 📸 Capturas Recomendadas

Para demostrar el chat en tu reporte/video:

### 1. Botón de Chat Cerrado
- Captura de la página del proyecto mostrando el botón 💬

### 2. Chat Abierto
- Captura del panel de chat desplegado

### 3. Mensaje Enviado
- Captura mostrando mensajes en el chat

### 4. Archivo Adjunto
- Captura de un mensaje con archivo adjuntado

---

## 🎬 Para el Video

### Script Sugerido (30 segundos):

```
"El chat está integrado en cada proyecto."

[Abrir un proyecto]

"Aquí en la esquina inferior derecha, vemos el botón de chat."

[Hacer clic en el botón]

"Al hacer clic, se abre el panel de chat en tiempo real."

[Enviar un mensaje]

"Podemos enviar mensajes instantáneamente."

[Adjuntar archivo]

"Y también adjuntar archivos como imágenes o documentos."

[Mostrar archivo subido]

"El archivo se almacena en Supabase Storage y se puede descargar."
```

---

## 🔧 Características del Chat

### Funcionalidades Implementadas:
- ✅ Mensajes en tiempo real
- ✅ Adjuntar archivos (imágenes, PDFs, documentos)
- ✅ Almacenamiento en KV Store (mensajes)
- ✅ Supabase Storage (archivos)
- ✅ URLs firmadas para descarga segura
- ✅ Historial de mensajes
- ✅ Nombre de usuario en cada mensaje
- ✅ Timestamp en cada mensaje

### Tipos de Archivos Soportados:
- Imágenes (PNG, JPG, GIF, etc.)
- Documentos (PDF, DOC, DOCX, etc.)
- Hojas de cálculo (XLS, XLSX, etc.)
- Presentaciones (PPT, PPTX, etc.)
- Archivos de texto (TXT, MD, etc.)
- Y más...

---

## ✅ Verificación del Chat

### Checklist:

- [ ] El botón 💬 aparece en la esquina inferior derecha de la página del proyecto
- [ ] Al hacer clic, el panel de chat se abre desde el lado derecho
- [ ] Puedo escribir y enviar mensajes
- [ ] Los mensajes aparecen inmediatamente en el chat
- [ ] Puedo hacer clic en el ícono 📎 para adjuntar archivos
- [ ] Los archivos se suben correctamente
- [ ] Aparece un enlace de descarga para el archivo
- [ ] Puedo descargar el archivo

---

## 📝 Resumen

**Pregunta:** ¿Dónde está el chat?

**Respuesta:**
1. Ve a **Proyectos**
2. Abre **UN proyecto** (haz clic en él)
3. Busca el **botón flotante 💬** en la **esquina inferior derecha**
4. **Haz clic** en él
5. **¡Listo!** El chat se abrirá

**Ubicación del código:**
- Frontend: `/src/app/components/ChatPanel.tsx`
- Backend: `/supabase/functions/server/chat-service.tsx`
- Integración: `/src/app/pages/ProjectDetails.tsx` (línea 507)

---

**¡El chat está ahí y funciona!** 💬✅

Si aún no lo ves, revisa la consola del navegador (F12) y comparte cualquier error que veas.

---

**Última actualización:** 9 de febrero de 2026
