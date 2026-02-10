# 🚀 SOLUCIÓN RÁPIDA - Error de Login

## ⚡ OPCIÓN 1: UN SOLO CLIC (RECOMENDADO)

### Desde la Página de Login

```
1. Abre: http://localhost:5173/login

2. Haz clic en el enlace:
   "🔧 Crear y usar usuario de prueba"
   
3. ¡LISTO! Serás redirigido al dashboard automáticamente
```

**Esto creará el usuario `admin@test.com` con contraseña `admin123` y hará login automáticamente.**

---

## 🔧 OPCIÓN 2: Debug Detallado

### Desde la Herramienta de Debug

```
1. Abre: http://localhost:5173/debug-auth

2. Haz clic en el botón verde:
   "🛠️ Quick Fix (Crear/Verificar y Login)"
   
3. Revisa el resultado en JSON

4. Si dice "ok: true", ve a /dashboard
```

---

## 📋 ¿Qué Hace el Quick Fix?

1. ✅ Intenta crear el usuario `admin@test.com`
2. ✅ Si ya existe, continúa sin error
3. ✅ Hace login automáticamente
4. ✅ Establece la sesión
5. ✅ Te redirige al dashboard

---

## ❓ Si Algo Sale Mal

### Revisa los Logs

**En el navegador (F12 > Console):**
```
Busca mensajes que empiecen con:
🔐 Login attempt...
✅ Login successful...
❌ Login error...
```

**En la terminal del servidor:**
```
Busca mensajes similares con emojis
```

### Prueba el Health Check

```
1. Ve a /debug-auth
2. Haz clic en "🏥 Test Health Check"
3. Debe decir "status": "healthy"
```

---

## 🎯 Resultado Esperado

Cuando funcione correctamente verás:

✅ Toast notification verde: "Usuario creado y sesión iniciada"  
✅ Redirección automática a `/dashboard`  
✅ Tu nombre aparece en la esquina superior derecha  
✅ Puedes navegar por todas las páginas  

---

## 💡 Credenciales de Prueba

```
Email:    admin@test.com
Password: admin123
Nombre:   Administrador
```

**Estas credenciales funcionan tanto para signup como para login.**

---

**¿Necesitas más ayuda?** Ve a `/debug-auth` y usa las herramientas interactivas.
