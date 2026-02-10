# 🛠️ COMANDOS ÚTILES PARA DEBUGGING

## 🔍 Verificar Estado de Autenticación

### 1. Ver sesión actual de Supabase
```javascript
(async () => {
  const { data, error } = await supabase.auth.getSession();
  console.log('=== SESIÓN ACTUAL ===');
  console.log('✅ Tiene sesión:', !!data.session);
  if (data.session) {
    console.log('👤 Usuario:', data.session.user.email);
    console.log('🆔 User ID:', data.session.user.id);
    console.log('⏰ Expira en:', new Date(data.session.expires_at * 1000).toLocaleString());
    console.log('🔑 Token:', data.session.access_token.substring(0, 20) + '...');
  }
  if (error) {
    console.error('❌ Error:', error);
  }
})();
```

### 2. Ver todos los datos de localStorage
```javascript
console.log('=== LOCAL STORAGE ===');
console.log('userId:', localStorage.getItem('userId'));
console.log('userName:', localStorage.getItem('userName'));

// Ver token de Supabase (busca la clave que empiece con sb-)
Object.keys(localStorage).forEach(key => {
  if (key.startsWith('sb-')) {
    console.log('🔑 Token Supabase:', key);
    try {
      const token = JSON.parse(localStorage.getItem(key));
      console.log('  - access_token:', token.access_token?.substring(0, 20) + '...');
      console.log('  - refresh_token:', token.refresh_token?.substring(0, 20) + '...');
      console.log('  - expires_at:', new Date(token.expires_at * 1000).toLocaleString());
    } catch (e) {
      console.log('  - (no se pudo parsear)');
    }
  }
});
```

### 3. Verificar configuración de Supabase
```javascript
console.log('=== CONFIGURACIÓN SUPABASE ===');
// Nota: No se puede acceder directamente a la config, pero puedes verificar comportamiento
console.log('Cliente creado:', !!supabase);
console.log('Auth disponible:', !!supabase.auth);
```

---

## 🧪 Probar Funcionalidades

### 1. Forzar refresh de sesión (solo para testing)
```javascript
(async () => {
  console.log('🔄 Intentando refresh...');
  const { data, error } = await supabase.auth.refreshSession();
  if (error) {
    console.error('❌ Error al refresh:', error);
  } else {
    console.log('✅ Refresh exitoso');
    console.log('Nuevo token:', data.session?.access_token.substring(0, 20) + '...');
  }
})();
```

### 2. Ver listeners de auth activos
```javascript
console.log('=== LISTENERS DE AUTH ===');
// Supabase no expone esto directamente, pero puedes verificar
// si onAuthStateChange funciona creando un listener temporal
const { data: { subscription } } = supabase.auth.onAuthStateChange((event, session) => {
  console.log('🔔 Evento detectado:', event);
  console.log('📊 Sesión:', !!session);
});
console.log('✅ Listener temporal creado (desuscríbete después)');
// Para desuscribir: subscription.unsubscribe();
```

### 3. Verificar tiempo hasta expiración
```javascript
(async () => {
  const { data } = await supabase.auth.getSession();
  if (data.session) {
    const expiresAt = data.session.expires_at * 1000;
    const now = Date.now();
    const diff = expiresAt - now;
    const minutes = Math.floor(diff / 60000);
    const seconds = Math.floor((diff % 60000) / 1000);
    console.log(`⏱️ Tiempo hasta expiración: ${minutes}m ${seconds}s`);
    if (minutes < 5) {
      console.warn('⚠️ Token expirará pronto, debería renovarse automáticamente');
    }
  }
})();
```

---

## 🔧 Limpiar y Resetear

### 1. Limpieza completa (reset total)
```javascript
// ⚠️ ADVERTENCIA: Esto cierra la sesión completamente
(async () => {
  console.log('🧹 Limpiando todo...');
  await supabase.auth.signOut();
  localStorage.clear();
  sessionStorage.clear();
  console.log('✅ Todo limpio. Recarga la página para continuar.');
})();
```

### 2. Solo cerrar sesión (correcto)
```javascript
// ✅ Forma correcta de cerrar sesión
(async () => {
  console.log('🚪 Cerrando sesión...');
  const { error } = await supabase.auth.signOut();
  if (error) {
    console.error('❌ Error:', error);
  } else {
    console.log('✅ Sesión cerrada correctamente');
  }
})();
```

### 3. Ver qué se limpia al hacer signOut
```javascript
// Ejecuta ANTES del signOut
const before = { ...localStorage };
console.log('📸 Estado ANTES:', Object.keys(before));

await supabase.auth.signOut();

// Ejecuta DESPUÉS del signOut
const after = { ...localStorage };
console.log('📸 Estado DESPUÉS:', Object.keys(after));

const removed = Object.keys(before).filter(k => !after[k]);
console.log('🗑️ Claves eliminadas:', removed);
```

---

## 📊 Monitorear en Tiempo Real

### 1. Logger de eventos de auth (muy útil)
```javascript
console.log('🎧 Iniciando logger de auth...');
const { data: { subscription } } = supabase.auth.onAuthStateChange((event, session) => {
  const timestamp = new Date().toLocaleTimeString();
  console.log(`[${timestamp}] 🔔 ${event}`);
  
  switch(event) {
    case 'SIGNED_IN':
      console.log('  ✅ Usuario:', session?.user?.email);
      break;
    case 'SIGNED_OUT':
      console.log('  🚪 Sesión cerrada');
      break;
    case 'TOKEN_REFRESHED':
      console.log('  🔄 Token renovado automáticamente');
      break;
    case 'USER_UPDATED':
      console.log('  👤 Usuario actualizado');
      break;
    case 'INITIAL_SESSION':
      console.log('  🔵 Sesión inicial cargada');
      break;
  }
});

console.log('✅ Logger activo. Para detenerlo, ejecuta: subscription.unsubscribe()');
```

### 2. Verificar persistencia automática
```javascript
// Ejecuta esto ANTES de recargar la página
console.log('📸 Estado ANTES de recargar:');
(async () => {
  const { data } = await supabase.auth.getSession();
  console.log('  - Tiene sesión:', !!data.session);
  console.log('  - Usuario:', data.session?.user?.email);
  console.log('  - Token:', data.session?.access_token.substring(0, 20) + '...');
  console.log('💡 Ahora recarga la página y ejecuta el mismo comando');
})();
```

---

## 🎯 Diagnosticar Problemas Comunes

### Problema 1: "No puedo hacer login"
```javascript
console.log('🔍 DIAGNÓSTICO DE LOGIN');
console.log('1. Verificando configuración...');
console.log('  - Cliente Supabase:', !!supabase);

// Intenta un login de prueba
const testEmail = 'test@example.com';
const testPass = 'testpass123';

(async () => {
  console.log('2. Intentando login de prueba...');
  const { data, error } = await supabase.auth.signInWithPassword({
    email: testEmail,
    password: testPass,
  });
  
  if (error) {
    console.error('❌ Error de login:', error.message);
    console.log('💡 Posibles causas:');
    console.log('  - Usuario no existe');
    console.log('  - Contraseña incorrecta');
    console.log('  - Credenciales de Supabase incorrectas');
  } else {
    console.log('✅ Login exitoso');
    console.log('  - Usuario:', data.session?.user?.email);
  }
})();
```

### Problema 2: "Sesión no persiste al recargar"
```javascript
console.log('🔍 DIAGNÓSTICO DE PERSISTENCIA');

// Verificar que el token esté guardado
const keys = Object.keys(localStorage).filter(k => k.startsWith('sb-'));
console.log('1. Tokens de Supabase encontrados:', keys.length);

if (keys.length === 0) {
  console.error('❌ No hay tokens guardados');
  console.log('💡 Verifica que persistSession: true en la config');
} else {
  console.log('✅ Token encontrado:', keys[0]);
  
  // Verificar que se pueda leer
  try {
    const tokenData = JSON.parse(localStorage.getItem(keys[0]));
    console.log('2. Token válido:', !!tokenData.access_token);
    console.log('3. Expira en:', new Date(tokenData.expires_at * 1000).toLocaleString());
  } catch (e) {
    console.error('❌ Token corrupto:', e);
  }
}
```

### Problema 3: "Redirección infinita"
```javascript
console.log('🔍 DIAGNÓSTICO DE REDIRECCIÓN');

let redirectCount = 0;
const originalNavigate = window.history.pushState;

window.history.pushState = function(...args) {
  redirectCount++;
  console.log(`🔄 Redirección #${redirectCount}:`, args[2]);
  
  if (redirectCount > 5) {
    console.error('❌ CICLO INFINITO DETECTADO');
    console.log('💡 Revisa AuthGuard y Login - pueden estar compitiendo');
    return;
  }
  
  return originalNavigate.apply(window.history, args);
};

console.log('✅ Monitor de redirecciones activo');
```

---

## 📝 Template de Reporte de Problema

```javascript
// Ejecuta esto y copia el resultado completo
console.log('=== REPORTE DE DIAGNÓSTICO ===');
console.log('Fecha:', new Date().toLocaleString());
console.log('Navegador:', navigator.userAgent);
console.log('');

(async () => {
  // Sesión
  const { data, error } = await supabase.auth.getSession();
  console.log('SESIÓN:');
  console.log('  - Tiene sesión:', !!data.session);
  console.log('  - Error:', error?.message || 'ninguno');
  if (data.session) {
    console.log('  - Usuario:', data.session.user.email);
    console.log('  - Expira:', new Date(data.session.expires_at * 1000).toLocaleString());
  }
  console.log('');
  
  // localStorage
  console.log('LOCAL STORAGE:');
  const supabaseKeys = Object.keys(localStorage).filter(k => k.startsWith('sb-'));
  console.log('  - Tokens Supabase:', supabaseKeys.length);
  console.log('  - userId:', localStorage.getItem('userId') || 'no guardado');
  console.log('  - userName:', localStorage.getItem('userName') || 'no guardado');
  console.log('');
  
  // URL actual
  console.log('UBICACIÓN:');
  console.log('  - URL:', window.location.href);
  console.log('  - Ruta:', window.location.pathname);
  console.log('');
  
  console.log('=== FIN DEL REPORTE ===');
  console.log('Copia todo lo de arriba para reportar el problema');
})();
```

---

## 💡 Tips

1. **Usa el logger de auth** para ver qué eventos se disparan
2. **Verifica el token de Supabase** con el comando de localStorage
3. **Monitorea redirecciones** si sospechas ciclos infinitos
4. **Genera un reporte completo** antes de pedir ayuda

---

## ⚠️ Advertencias

- ❌ NO ejecutes `localStorage.clear()` mientras debuggeas (destruirá la sesión)
- ❌ NO llames `refreshSession()` repetidamente (puede invalidar la sesión)
- ✅ USA `signOut()` para cerrar sesión correctamente
- ✅ CONFÍA en los logs con emoji (🔐 ✅ ❌) para seguir el flujo

---

Guarda este archivo como referencia para debugging futuro 🚀
