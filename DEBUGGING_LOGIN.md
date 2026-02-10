# Guía de Debugging - Problema de Login

## 🚨 INSTRUCCIONES INMEDIATAS

### Antes de Probar:

1. **Abre la consola del navegador** (presiona F12)
2. **Limpia todo** ejecutando:
   ```javascript
   localStorage.clear();
   sessionStorage.clear();
   ```
3. **Recarga la página** con Ctrl+F5 (o Cmd+Shift+R en Mac)

### Al Hacer Login:

1. **Mantén la consola ABIERTA todo el tiempo**
2. Ingresa tus credenciales
3. Haz clic en "Iniciar Sesión"
4. **OBSERVA los logs en la consola**
5. **COPIA todos los logs** que aparezcan

## 📋 Logs Esperados

### ✅ Flujo EXITOSO (lo que deberías ver):

```
🔐 Attempting login...
✅ Login successful: { userId: "...", expiresAt: "..." }
💾 Session data saved to localStorage
🚀 Navigating to dashboard...
🔧 AuthGuard mounted
🔍 Checking authentication...
👂 Setting up auth state listener
📊 Session check result: { hasSession: true, userId: "...", ... }
✅ Valid session found
💾 Syncing session to localStorage (puede aparecer o no)
✅ AuthGuard: User authenticated successfully
✨ Rendering protected content
🔔 Auth state changed: { event: "INITIAL_SESSION", hasSession: true, ... }
🔵 Initial session event (handled by checkAuth)
```

### ❌ Flujo con PROBLEMA (si ves esto, hay un error):

```
🔐 Attempting login...
✅ Login successful: { userId: "...", expiresAt: "..." }
💾 Session data saved to localStorage
🚀 Navigating to dashboard...
🔧 AuthGuard mounted
🔍 Checking authentication...
👂 Setting up auth state listener
📊 Session check result: { hasSession: false, ... }
❌ No valid session found
🔄 Redirecting to login...
```

O también (otro tipo de error):

```
... login exitoso ...
🔔 Auth state changed: { event: "SIGNED_OUT", hasSession: false, ... }
🚪 User signed out
🔄 Redirecting to login...
```

## Problemas Comunes y Soluciones

### Problema 1: "hasSession: false" inmediatamente después del login

**Causa**: Supabase no está persistiendo la sesión correctamente.

**Solución**:
1. Verificar que la configuración de Supabase tenga `persistSession: true`
2. Verificar que no haya errores de CORS
3. Verificar que las credenciales de Supabase sean correctas

### Problema 2: "Auth state changed: SIGNED_OUT" sin hacer logout

**Causa**: Algo está llamando a `signOut()` o invalidando la sesión.

**Solución**:
1. Buscar en el código cualquier llamada a `supabase.auth.signOut()`
2. Verificar que no haya múltiples instancias del cliente de Supabase
3. Verificar que el servidor no esté rechazando el token

### Problema 3: La sesión existe en Supabase pero no en localStorage

**Causa**: El AuthGuard debería sincronizarlo automáticamente.

**Solución**:
1. Verificar que el log "🔄 Syncing token to localStorage" aparece
2. Verificar permisos del navegador para localStorage
3. Probar en modo incógnito

### Problema 4: Ciclo infinito de redirecciones

**Causa**: El AuthGuard y la página de Login están compitiendo.

**Solución**:
1. Verificar que la página de Login NO use AuthGuard
2. Verificar que el useEffect del Login tenga la dependencia `[navigate]`
3. Verificar que se use `replace: true` en las navegaciones

## Próximos Pasos según los Resultados

### Si los logs muestran login exitoso pero luego "hasSession: false":
- El problema está en la persistencia de Supabase
- Revisar configuración del cliente de Supabase
- Verificar credenciales del proyecto

### Si los logs muestran "SIGNED_OUT" inesperado:
- Hay algo llamando a signOut() o invalidando la sesión
- Buscar en el código otras verificaciones de auth
- Verificar que no haya conflictos con otros listeners

### Si los logs no aparecen en absoluto:
- Hay un error de JavaScript bloqueando la ejecución
- Revisar la consola para errores de sintaxis
- Verificar que los archivos se hayan guardado correctamente

## Comandos Útiles para Testing

### Verificar estado completo:
```javascript
console.log('=== ESTADO COMPLETO ===');
console.log('localStorage:', {
  access_token: !!localStorage.getItem('access_token'),
  userId: localStorage.getItem('userId'),
  userName: localStorage.getItem('userName')
});

(async () => {
  const { data } = await window.__SUPABASE__.auth.getSession();
  console.log('Supabase:', {
    hasSession: !!data.session,
    userId: data.session?.user?.id
  });
})();
```

### Forzar refresh de sesión:
```javascript
(async () => {
  const { data, error } = await window.__SUPABASE__.auth.refreshSession();
  console.log('Refresh result:', {
    success: !!data.session,
    error: error?.message
  });
})();
```

### Ver todos los listeners activos:
```javascript
console.log('Listeners de auth:', window.__SUPABASE__.auth.onAuthStateChange);
```

## Información para Reportar

Si el problema persiste, por favor copia y pega:

1. **Todos los logs de la consola** desde el momento del login hasta la redirección
2. **El resultado del comando de verificar estado completo**
3. **Mensajes de error** (si hay alguno en rojo en la consola)
4. **URL del proyecto de Supabase** (sin credenciales)
5. **Versión del navegador** que estás usando

Con esta información podremos identificar exactamente dónde está fallando el sistema de autenticación.