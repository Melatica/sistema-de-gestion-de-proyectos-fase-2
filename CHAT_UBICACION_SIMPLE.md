# 💬 DÓNDE ESTÁ EL CHAT - GUÍA ULTRA SIMPLE

## En 3 Pasos:

### 1️⃣ Ve a "Proyectos"
Haz clic en "Proyectos" en la barra lateral izquierda.

### 2️⃣ Abre UN Proyecto
Haz clic en cualquier proyecto de la lista.

### 3️⃣ Busca el Botón 💬
En la esquina inferior derecha verás un botón flotante redondo con un ícono de mensaje.

---

## Visual:

```
┌────────────────────────────────────────┐
│  Nombre del Proyecto                   │
│                                         │
│  [Tareas Kanban aquí]                  │
│                                         │
│                                         │
│                              ┌────┐    │
│                              │ 💬 │ ← AQUÍ
│                              └────┘    │
└────────────────────────────────────────┘
```

---

## Archivo del Código:

**Frontend:** `/src/app/components/ChatPanel.tsx`

**Integrado en:** `/src/app/pages/ProjectDetails.tsx` (línea 507)

---

## Si No Lo Ves:

1. Asegúrate de estar en la URL: `http://localhost:5173/projects/[ID]`
2. NO en: `http://localhost:5173/projects` (esta es la lista, no el detalle)

---

**¡Eso es todo!** 💬
