# 🔧 Solución: Error "Invalid login credentials"

## 🎯 Problema

Estás recibiendo el error:
```
❌ Login error: Invalid login credentials
```

## 🔍 Causa

Este error ocurre cuando:
1. **El usuario NO existe en la base de datos** (causa más común)
2. La contraseña es incorrecta
3. El email está escrito incorrectamente

## ✅ Solución Rápida (3 pasos)

### Paso 1: Accede a la Herramienta de Debug

1. Ve a: **http://localhost:3000/debug-auth**
   - O haz clic en "🔧 Herramienta de Debug" desde la página de login

### Paso 2: Crea el Usuario de Prueba

1. En la página de Debug, verás los campos:
   - Nombre: `Administrador`
   - Email: `admin@test.com`
   - Password: `admin123`

2. Haz clic en el botón **"📝 Test Signup (Crear Usuario)"**

3. Verás el resultado en la pantalla:
   ```json
   {
     "type": "signup",
     "status": 200,
     "ok": true,
     "data": {
       "user": { ... },
       "message": "User created successfully"
     }
   }
   ```

### Paso 3: Prueba el Login

1. Haz clic en **"🔐 Test Login (Servidor)"**

2. Deberías ver:
   ```json
   {
     "type": "login",
     "status": 200,
     "ok": true,
     "data": {
       "session": { ... },
       "user": { ... },
       "message": "Login successful"
     }
   }
   ```

3. Si ves esto, ¡el login funciona! Ahora puedes volver a `/login` y usar las credenciales.

## 🔄 Solución Alternativa: Crear Usuario desde Signup

Si prefieres usar la interfaz normal:

1. Ve a **http://localhost:3000/signup**

2. Completa el formulario:
   - Nombre: `Test User`
   - Email: `test@example.com`
   - Password: `password123`

3. Haz clic en **"Crear Cuenta"**

4. Serás redirigido a `/login`

5. Usa las mismas credenciales que acabas de crear

## 📊 Verificar si el Usuario Existe

### Opción A: Desde la Herramienta de Debug

1. Ve a `/debug-auth`
2. Haz clic en **"🏥 Test Health Check"**
3. Verifica que el servidor esté funcionando

### Opción B: Revisar los Logs del Servidor

1. Abre la terminal donde corre el servidor
2. Intenta hacer login
3. Los logs mostrarán:

**Si el usuario NO existe:**
```
🔐 Login attempt for email: admin@test.com
📡 Attempting to authenticate with Supabase...
❌ Supabase auth error: { message: 'Invalid login credentials' }
👤 User admin@test.com exists: false
⚠️ User does not exist in database
```

**Si el usuario existe pero la contraseña es incorrecta:**
```
🔐 Login attempt for email: admin@test.com
📡 Attempting to authenticate with Supabase...
❌ Supabase auth error: { message: 'Invalid login credentials' }
👤 User admin@test.com exists: true
⚠️ User exists but password is incorrect
```

**Si todo está correcto:**
```
🔐 Login attempt for email: admin@test.com
📡 Attempting to authenticate with Supabase...
✅ Login successful for user: { id: '...', email: 'admin@test.com', name: 'Administrador' }
```

## 🛠️ Debugging Avanzado

### 1. Verificar el Health Check del Servidor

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
    ...
  }
}
```

### 2. Crear Usuario Manualmente con cURL

```bash
curl -X POST \
  https://YOUR_PROJECT_ID.supabase.co/functions/v1/make-server-d010d7b6/signup \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -d '{
    "email": "admin@test.com",
    "password": "admin123",
    "name": "Administrador"
  }'
```

### 3. Intentar Login Manualmente con cURL

```bash
curl -X POST \
  https://YOUR_PROJECT_ID.supabase.co/functions/v1/make-server-d010d7b6/login \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -d '{
    "email": "admin@test.com",
    "password": "admin123"
  }'
```

### 4. Verificar desde el Frontend

Abre la consola del navegador en `/debug-auth` y ejecuta:

```javascript
// Verificar configuración
console.log('Project ID:', import.meta.env.VITE_SUPABASE_PROJECT_ID);

// Crear usuario
const signupResponse = await fetch(
  'https://YOUR_PROJECT_ID.supabase.co/functions/v1/make-server-d010d7b6/signup',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer YOUR_ANON_KEY',
    },
    body: JSON.stringify({
      email: 'test@example.com',
      password: 'test123',
      name: 'Test User'
    }),
  }
);
console.log(await signupResponse.json());

// Intentar login
const loginResponse = await fetch(
  'https://YOUR_PROJECT_ID.supabase.co/functions/v1/make-server-d010d7b6/login',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer YOUR_ANON_KEY',
    },
    body: JSON.stringify({
      email: 'test@example.com',
      password: 'test123'
    }),
  }
);
console.log(await loginResponse.json());
```

## 🚨 Errores Comunes y Soluciones

### Error: "User already registered"

**Causa:** El usuario ya existe en la base de datos

**Solución:** Usa ese email y password para hacer login, o crea un nuevo usuario con un email diferente

### Error: "Email must be a valid email"

**Causa:** El formato del email es inválido

**Solución:** Usa un email válido, como `test@example.com`

### Error: "Password should be at least 6 characters"

**Causa:** La contraseña es muy corta

**Solución:** Usa una contraseña de al menos 6 caracteres

### Error: "Failed to fetch"

**Causa:** El servidor no está corriendo o no es accesible

**Solución:**
1. Verifica que Docker esté corriendo: `docker-compose ps`
2. Revisa los logs: `docker-compose logs server`
3. Reinicia el servidor: `docker-compose restart server`

### Error: No recibo ninguna respuesta

**Causa:** Problema de red o CORS

**Solución:**
1. Abre las DevTools del navegador (F12)
2. Ve a la pestaña "Network"
3. Intenta hacer login de nuevo
4. Busca la petición a `/login`
5. Revisa el status code y la respuesta

## 📋 Checklist de Verificación

Antes de continuar, asegúrate de:

- [ ] El servidor está corriendo (`docker-compose ps` o verificar en el navegador)
- [ ] Puedes acceder a `/debug-auth`
- [ ] Has creado un usuario con "Test Signup"
- [ ] El signup retorna status 200
- [ ] Has probado el login con las mismas credenciales
- [ ] Los logs del servidor muestran "Login successful"

## ✅ Siguiente Paso

Una vez que hayas creado el usuario y verificado que funciona:

1. Ve a **http://localhost:3000/login**
2. Haz clic en **"Usar credenciales de prueba"** 
3. Haz clic en **"Iniciar Sesión"**
4. Deberías ser redirigido a `/dashboard`

## 💡 Recomendación Final

**USA LA HERRAMIENTA DE DEBUG** en `/debug-auth` - es la forma más fácil y rápida de diagnosticar y solucionar problemas de autenticación.

La herramienta te muestra:
- ✅ Si el servidor está funcionando
- ✅ Si el usuario se creó correctamente
- ✅ Si el login funciona
- ✅ Qué errores específicos estás recibiendo
- ✅ La sesión actual del navegador

---

**¿Sigues teniendo problemas?**

Comparte:
1. Los logs que ves en la terminal del servidor
2. Los resultados de la herramienta de debug
3. Screenshots de cualquier error

¡Estoy aquí para ayudarte! 🚀
