# 🚀 Cómo Ejecutar el Sistema de Gestión de Proyectos

## ⚡ INICIO RÁPIDO

### **Opción 1: Comando Rápido (Recomendado)**

Abre la terminal en la carpeta del proyecto y ejecuta:

```bash
npm run dev
```

**Luego abre tu navegador en:**
```
http://localhost:5173
```

---

## 📋 INSTRUCCIONES PASO A PASO

### **PASO 1: Abrir Terminal**

#### **Windows:**
- Opción A: Click derecho en la carpeta del proyecto → "Abrir en Terminal"
- Opción B: Presiona `Win + R`, escribe `cmd`, presiona Enter, luego navega con `cd` a la carpeta

#### **Mac:**
- Click derecho en la carpeta → "New Terminal at Folder"
- O abre Terminal y usa `cd` para navegar a la carpeta

#### **Linux:**
- Click derecho en la carpeta → "Open in Terminal"
- O abre terminal y navega con `cd`

---

### **PASO 2: Verificar Node.js**

Antes de ejecutar, verifica que Node.js esté instalado:

```bash
node --version
```

**Deberías ver algo como:** `v18.0.0` o superior

**Si no está instalado:**
- Descarga de: https://nodejs.org/ (versión LTS)
- Instala y reinicia la terminal

---

### **PASO 3: Instalar Dependencias (Primera vez solamente)**

Si es la primera vez que ejecutas el proyecto, instala las dependencias:

```bash
npm install
```

**Esto tomará 2-5 minutos.** Verás muchas líneas instalando paquetes.

---

### **PASO 4: Ejecutar el Servidor de Desarrollo**

```bash
npm run dev
```

**Verás algo como:**

```
  VITE v6.3.5  ready in 1234 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

---

### **PASO 5: Abrir en el Navegador**

1. **Abre tu navegador** (Chrome, Firefox, Edge, Safari)

2. **Navega a:**
   ```
   http://localhost:5173
   ```

3. **¡Listo!** Verás la aplicación funcionando 🎉

---

## 🌐 PÁGINAS DISPONIBLES

Una vez que la aplicación esté corriendo, puedes visitar:

| URL | Página | Descripción |
|-----|--------|-------------|
| `http://localhost:5173/` | **Home / Login** | Página de inicio de sesión |
| `http://localhost:5173/dashboard` | **Dashboard** | Panel principal con estadísticas |
| `http://localhost:5173/projects` | **Proyectos** | Gestión de proyectos |
| `http://localhost:5173/kanban` | **Kanban Board** | Tablero de tareas drag & drop |
| `http://localhost:5173/team` | **Equipo** | Gestión de miembros del equipo |
| `http://localhost:5173/scrum` | **Scrum Board** | Visualización de metodología Scrum ⭐ |
| `http://localhost:5173/onboarding` | **Guía de Inicio** | Tour guiado de la aplicación |

---

## 🎯 PARA EL VIDEO Y CAPTURAS

### **Páginas importantes para mostrar:**

1. **Dashboard** - Muestra gráficos y estadísticas
2. **Kanban Board** - Demuestra drag & drop
3. **Scrum Board** - ⭐ **MUY IMPORTANTE** para punto 5
4. **Proyectos** - CRUD de proyectos
5. **Equipo** - Gestión de usuarios

### **Navegación en Scrum Board:**

El Scrum Board tiene **5 tabs interactivos**:

```
http://localhost:5173/scrum
```

**Tab 1:** Equipo Scrum (7 miembros)  
**Tab 2:** Product Backlog (17 historias)  
**Tab 3:** Planificación de Sprints (3 sprints)  
**Tab 4:** Daily Standups (10+ reuniones)  
**Tab 5:** Ceremonias y Métricas  

---

## 🎬 PARA GRABAR EL VIDEO

### **Antes de grabar:**

1. **Ejecuta la aplicación:**
   ```bash
   npm run dev
   ```

2. **Abre en navegador:**
   ```
   http://localhost:5173
   ```

3. **Navega a Scrum Board:**
   ```
   http://localhost:5173/scrum
   ```

4. **Prueba cada tab** para asegurarte que todo funciona

5. **Maximiza el navegador** (F11 en Windows/Linux)

6. **Cierra distracciones** (cerrar otras tabs, notificaciones)

---

## 📸 PARA TOMAR CAPTURAS

### **Capturas de la aplicación:**

1. **Ejecuta la app:** `npm run dev`

2. **Abre cada página** que necesitas capturar

3. **Toma screenshots:**
   - **Windows:** Win + Shift + S
   - **Mac:** Cmd + Shift + 4
   - **Linux:** PrtScn o Flameshot

4. **Páginas clave para capturar:**
   - ✅ Dashboard con gráficos
   - ✅ Kanban Board con tareas
   - ✅ Scrum Board (todos los 5 tabs)
   - ✅ Proyectos
   - ✅ Equipo

---

## 🧪 PARA EJECUTAR TESTS

### **Tests automatizados:**

```bash
npm run test
```

**O para ver interfaz visual de tests:**

```bash
npm run test:ui
```

**Para ejecutar tests y salir:**

```bash
npm run test:run
```

**Para ver cobertura:**

```bash
npm run test:coverage
```

---

## 🛑 DETENER EL SERVIDOR

Cuando termines de usar la aplicación:

**En la terminal donde corre `npm run dev`:**
- Presiona `Ctrl + C`
- Confirma con `Y` si pregunta

---

## ⚠️ SOLUCIÓN DE PROBLEMAS

### **Problema: "npm: command not found"**

**Solución:** Instala Node.js desde https://nodejs.org/

---

### **Problema: "Port 5173 is already in use"**

**Solución 1:** Cierra otras instancias de la aplicación

**Solución 2:** Usa otro puerto:
```bash
npm run dev -- --port 3000
```
Luego abre: `http://localhost:3000`

---

### **Problema: "Cannot find module"**

**Solución:** Reinstala dependencias:
```bash
rm -rf node_modules
npm install
npm run dev
```

---

### **Problema: Página en blanco**

**Solución 1:** Verifica la consola del navegador (F12) para errores

**Solución 2:** Limpia caché del navegador (Ctrl + Shift + R)

**Solución 3:** Reinicia el servidor (Ctrl + C, luego `npm run dev`)

---

### **Problema: "ENOSPC: System limit for number of file watchers"** (Linux)

**Solución:**
```bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

## 🔧 COMANDOS ÚTILES

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia servidor de desarrollo |
| `npm run build` | Construye para producción |
| `npm run preview` | Vista previa de build de producción |
| `npm run test` | Ejecuta tests en modo watch |
| `npm run test:run` | Ejecuta tests una vez |
| `npm run test:ui` | Abre interfaz visual de tests |
| `npm run test:coverage` | Genera reporte de cobertura |

---

## 📊 ACCESO A DATOS DE PRUEBA

### **La aplicación incluye:**

✅ **Usuarios de ejemplo**  
✅ **Proyectos precargados**  
✅ **Tareas de ejemplo**  
✅ **Equipo Scrum completo**  
✅ **17 historias de usuario**  
✅ **3 sprints planificados**  
✅ **10+ daily standups documentados**  

**Todo visible en:**
```
http://localhost:5173/scrum
```

---

## 🎯 CHECKLIST ANTES DE GRABAR VIDEO

- [ ] Servidor corriendo (`npm run dev`)
- [ ] Navegador abierto en `http://localhost:5173`
- [ ] Navegado a `/scrum` para verificar contenido
- [ ] Todos los 5 tabs de Scrum funcionan
- [ ] Dashboard muestra gráficos correctamente
- [ ] Kanban Board permite drag & drop
- [ ] No hay errores en consola (F12)
- [ ] Navegador maximizado
- [ ] Otras tabs/ventanas cerradas
- [ ] Notificaciones desactivadas

---

## 💡 TIPS PARA EL VIDEO

1. **Inicia con Dashboard** - Muestra visualmente atractivo

2. **Navega fluido** - Usa el menú lateral para cambiar páginas

3. **Haz zoom si necesitas** - Ctrl + Plus para agrandar texto

4. **Muestra interactividad:**
   - Drag & drop en Kanban
   - Click en los tabs de Scrum
   - Filtros de proyectos

5. **Pausa en Scrum Board** - Es el punto clave (punto 5 del proyecto)

---

## 🚀 FLUJO DE DEMOSTRACIÓN SUGERIDO

Para el video, sigue este orden:

```
1. Dashboard (30 seg)
   → Muestra gráficos y estadísticas

2. Proyectos (30 seg)
   → Lista de proyectos, crear nuevo

3. Kanban Board (45 seg)
   → Drag & drop de tareas entre columnas

4. Scrum Board (2-3 min) ⭐
   Tab 1: Equipo (30 seg)
   Tab 2: Backlog (30 seg)
   Tab 3: Sprints (45 seg)
   Tab 4: Daily Standups (30 seg)
   Tab 5: Ceremonias (30 seg)

5. Tests (30 seg)
   → Terminal: npm run test:run
```

---

## 📁 ARCHIVOS IMPORTANTES

- **Código de la app:** `/src/app/App.tsx`
- **Scrum Board:** `/src/app/pages/ScrumBoard.tsx`
- **Configuración:** `/package.json`
- **Tests:** `/src/app/tests/`

---

## 🆘 AYUDA RÁPIDA

**¿La app no abre?**
→ Verifica que corra: `npm run dev` y ve a `http://localhost:5173`

**¿Página en blanco?**
→ Presiona F12, ve a Console, busca errores en rojo

**¿No hay datos?**
→ Navega a `/onboarding` para generar datos de ejemplo

**¿Tests no corren?**
→ Verifica que instalaste todo: `npm install`

---

## ✅ RESUMEN RÁPIDO

```bash
# 1. Instalar (primera vez)
npm install

# 2. Ejecutar
npm run dev

# 3. Abrir navegador
# http://localhost:5173

# 4. Ir a Scrum Board
# http://localhost:5173/scrum

# 5. Explorar los 5 tabs
```

---

**¡Listo para grabar tu video!** 🎬

Si tienes problemas, verifica:
1. ✅ Node.js instalado (`node --version`)
2. ✅ Dependencias instaladas (`npm install`)
3. ✅ Servidor corriendo (`npm run dev`)
4. ✅ URL correcta (`http://localhost:5173`)

**Última actualización:** 04 de febrero de 2026
