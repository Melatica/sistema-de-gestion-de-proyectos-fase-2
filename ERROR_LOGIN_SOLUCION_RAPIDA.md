# 🆘 ERROR "Invalid login credentials" - SOLUCIÓN INMEDIATA

## ⚡ SOLUCIÓN EN 3 CLICS (30 SEGUNDOS)

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. Abre tu navegador                                   │
│  2. Ve a: http://localhost:5173/login                   │
│  3. Haz clic en: "🔧 Crear y usar usuario de prueba"    │
│                                                         │
│  ✅ ¡LISTO! Estarás en el dashboard automáticamente    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 🎯 ¿Qué hace este botón?

1. **Crea** el usuario `admin@test.com` (o verifica si existe)
2. **Inicia sesión** automáticamente
3. **Te redirige** al dashboard

**NO necesitas escribir nada, todo es automático.**

---

## 🔧 Opción Alternativa: Debug Auth

Si prefieres ver más detalles:

```
1. Ve a: http://localhost:5173/debug-auth
2. Haz clic en: "🛠️ Quick Fix (Crear/Verificar y Login)"
3. Revisa el resultado en JSON
```

---

## ✅ ¿Funcionó?

Deberías ver:

- ✅ Notificación verde: "Usuario creado y sesión iniciada"
- ✅ Estás en `/dashboard`
- ✅ Tu nombre aparece arriba a la derecha

---

## ❌ Si NO funcionó

1. **Abre la consola del navegador** (F12)
2. **Busca mensajes rojos** (errores)
3. **Copia el error** y léelo

### Errores Comunes:

**"Failed to fetch"**
- ❌ El servidor no está corriendo
- ✅ Ejecuta: `npm run dev` (o lo que uses para iniciar)

**"SUPABASE_URL is not defined"**
- ❌ Faltan variables de entorno
- ✅ Verifica que exista `/utils/supabase/info.tsx`

---

## 📋 Credenciales de Prueba

```
Email:    admin@test.com
Password: admin123
```

Usa estas para:
- Login manual
- Pruebas
- Demo

---

## 📚 Más Información

- **Guía completa:** `/SOLUCION_LOGIN_DEFINITIVA.md`
- **Índice general:** `/INDICE_DOCUMENTACION.md`
- **Inicio rápido:** `/INICIO_RAPIDO.md`

---

## 🔍 Debugging Avanzado

Si eres curioso y quieres ver qué está pasando:

1. **Health Check:** `/debug-auth` → "🏥 Test Health Check"
2. **Crear usuario:** `/debug-auth` → "📝 Test Signup"
3. **Login:** `/debug-auth` → "🔐 Test Login (Servidor)"
4. **Ver sesión:** `/debug-auth` → "🔍 Verificar Sesión Actual"

Cada botón te muestra el resultado en JSON.

---

## 🎉 Resumen

**PROBLEMA:** Error "Invalid login credentials"

**CAUSA:** El usuario no existe en la base de datos

**SOLUCIÓN:** Un botón que crea el usuario automáticamente

**RESULTADO:** Login exitoso en segundos

---

**¿Listo para usar el sistema?** → Haz clic en el botón y ¡listo! 🚀
