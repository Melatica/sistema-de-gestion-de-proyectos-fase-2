# 🚀 Guía Rápida de Login - Sistema de Gestión de Proyectos

## ⚡ Inicio Rápido (2 minutos)

### Paso 1: Asegúrate de que el servidor esté corriendo

```bash
# Si usas Docker
docker-compose up -d

# O si ejecutas localmente
npm run dev
```

### Paso 2: Crea un usuario de prueba

**Opción A: Usar el botón en la interfaz**
1. Ve a http://localhost:3000/login
2. Haz clic en **"Usar credenciales de prueba"**
3. Se auto-completarán los campos:
   - Email: `admin@test.com`
   - Password: `admin123`
4. Haz clic en **"Iniciar Sesión"**

**Opción B: Crear el usuario manualmente**
1. Ve a http://localhost:3000/signup
2. Completa el formulario:
   - Nombre: `Administrador`
   - Email: `admin@test.com`
   - Password: `admin123`
3. Haz clic en **"Crear Cuenta"**
4. Serás redirigido a `/login`
5. Ingresa las mismas credenciales

**Opción C: Usar el script automatizado**

En Linux/Mac:
```bash
chmod +x scripts/create-demo-user.sh
./scripts/create-demo-user.sh
```

En Windows:
```bash
scripts\create-demo-user.bat
```

### Paso 3: ¡Listo!

Ahora puedes acceder a todas las funcionalidades:
- 📊 Dashboard con estadísticas
- 📁 Gestión de proyectos
- 📋 Sistema Kanban para tareas
- 👥 Administración de equipos
- 💬 Chat en tiempo real
- 🔔 Notificaciones en tiempo real
- ⚙️ Panel de administración del sistema

## 🔑 Credenciales de Demostración

```
Email:    admin@test.com
Password: admin123
```

## ❓ Problemas Comunes

### No puedo iniciar sesión

**1. ¿El servidor está corriendo?**
```bash
# Verifica el estado
curl http://localhost:3000/api/health

# O verifica los contenedores Docker
docker-compose ps
```

**2. ¿El usuario existe?**
- Intenta crear la cuenta primero en `/signup`
- O usa el script `create-demo-user.sh`

**3. ¿Las credenciales son correctas?**
- Email: `admin@test.com` (todo en minúsculas)
- Password: `admin123` (exactamente 8 caracteres)

### Error "Invalid login credentials"

Este error significa que:
- El email no existe en la base de datos
- La contraseña es incorrecta

**Solución:**
1. Ve a `/signup` y crea una nueva cuenta
2. O asegúrate de escribir correctamente las credenciales

### Error "No session received"

Este error indica un problema con el servidor.

**Solución:**
1. Revisa los logs del servidor:
   ```bash
   docker-compose logs server
   ```

2. Verifica que las variables de entorno estén configuradas:
   ```bash
   echo $SUPABASE_URL
   echo $SUPABASE_ANON_KEY
   ```

3. Reinicia el servidor:
   ```bash
   docker-compose restart server
   ```

### La página se queda en "Verificando sesión..."

**Solución:**
1. Abre las DevTools del navegador (F12)
2. Ve a la pestaña "Console"
3. Busca mensajes de error
4. Recarga la página (F5)
5. Si persiste, limpia el localStorage:
   ```javascript
   localStorage.clear()
   ```
   Y recarga de nuevo

### No puedo crear una cuenta (error en /signup)

**Posibles causas:**
- El email ya está registrado
- La contraseña es muy corta (mínimo 6 caracteres)
- Problema de conexión con el servidor

**Solución:**
1. Intenta con un email diferente
2. Usa una contraseña de al menos 6 caracteres
3. Revisa la consola del navegador para más detalles

## 🔧 Verificación del Sistema

### 1. Verifica que el servidor responde

```bash
curl https://YOUR_PROJECT_ID.supabase.co/functions/v1/make-server-d010d7b6/health
```

Deberías ver:
```json
{
  "status": "ok",
  "architecture": "microservices",
  "services": {
    "auth": "healthy",
    "projects": "healthy",
    ...
  }
}
```

### 2. Verifica el cliente de Supabase

Abre la consola del navegador en cualquier página y ejecuta:

```javascript
// Importa el cliente (si estás en una página de la app)
import { supabase } from '@/lib/supabase';

// Verifica la sesión
const { data, error } = await supabase.auth.getSession();
console.log('Session:', data);
console.log('Error:', error);
```

### 3. Logs útiles para debugging

**Frontend (Consola del navegador):**
- `🔐 Attempting login via server...` - Iniciando login
- `✅ Login successful` - Login exitoso
- `❌ Login error` - Error en el login
- `🚀 Navigating to dashboard` - Redirigiendo

**Backend (Terminal/Docker logs):**
- `Login successful for user: [id]` - Usuario autenticado
- `Login error:` - Error en autenticación
- `Signup successful` - Usuario creado

## 📚 Recursos Adicionales

- **Documentación completa:** Ver `/SOLUCION_LOGIN.md`
- **Arquitectura:** Ver `/docs/ARQUITECTURA_PUBSUB_WEBSOCKETS.md`
- **Guía de uso:** Ver `/TUTORIAL_USO.md`
- **Video tutorial:** Ver `/docs/GUIA_VIDEO_PRESENTACION.md`

## 🆘 Soporte

Si ninguna de las soluciones anteriores funciona:

1. **Revisa los archivos de documentación:**
   - `/SOLUCION_LOGIN.md` - Solución detallada
   - `/DEBUGGING_LOGIN.md` - Guía de debugging
   - `/CORRECCIONES_LOGIN.md` - Historial de correcciones

2. **Verifica la configuración:**
   - `.env` tiene las variables correctas
   - `utils/supabase/info.tsx` tiene el projectId correcto
   - El servidor de Supabase está activo

3. **Reinicia todo el sistema:**
   ```bash
   docker-compose down
   docker-compose up --build
   ```

## ✅ Checklist Final

Antes de reportar un problema, verifica:

- [ ] El servidor está corriendo (`docker-compose ps`)
- [ ] Puedes acceder a http://localhost:3000
- [ ] El endpoint `/health` responde correctamente
- [ ] Has intentado crear una cuenta en `/signup`
- [ ] Has probado las credenciales de demostración
- [ ] Has revisado los logs del servidor
- [ ] Has revisado la consola del navegador
- [ ] Has limpiado el localStorage
- [ ] Has recargado la página

---

**¿Todo listo?** 🎉

Ahora puedes explorar todas las funcionalidades del sistema de gestión de proyectos. ¡Disfruta!
