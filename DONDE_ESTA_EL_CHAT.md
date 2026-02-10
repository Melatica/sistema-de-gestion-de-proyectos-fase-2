# 🔍 ¿Dónde está el Chat?

## Ubicación del Chat

El chat está **dentro de cada proyecto individual**, NO en el dashboard principal.

## Paso a Paso

### 1. Inicia la aplicación
```bash
npm run dev
```

### 2. Inicia sesión
- Email y contraseña

### 3. Ve a Proyectos
- Desde el Dashboard, clic en **"Ver Proyectos"**

### 4. Abre UN proyecto
- Clic en **"Ver Detalles"** de cualquier proyecto
- O crea uno nuevo si no tienes

### 5. Busca el botón flotante
- **Esquina inferior derecha** de la pantalla
- Icono de mensaje: 💬
- Botón circular azul

### 6. Haz clic en el botón
- El panel de chat se abre

## ¿No ves el botón?

### Verifica que estás en la página correcta:

**URL correcta:**
```
http://localhost:5173/projects/[algún-id]
```

**Pantalla correcta:**
Debes ver las 3 columnas de tareas:
- Por Hacer
- En Progreso  
- Completadas

**Si estás aquí, el chat está disponible.**

## Si aún no lo ves:

1. Refresca la página (F5)
2. Abre la consola del navegador (F12)
3. Busca errores en rojo
4. Si hay un error, revisa que el servidor esté corriendo

## Archivos del Chat

- Componente: `/src/app/components/ChatPanel.tsx`
- Usado en: `/src/app/pages/ProjectDetails.tsx` (línea 507)

## ¿Necesitas crear un proyecto de prueba?

1. Dashboard → "Ver Proyectos"
2. "+ Nuevo Proyecto"
3. Nombre: "Proyecto de Prueba"
4. Descripción: "Para probar el chat"
5. Crear
6. "Ver Detalles"
7. Ahora sí verás el botón de chat 💬
