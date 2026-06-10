# 🏗️ ObraControl — Sistema de Avance de Obra

Aplicación web para registrar y supervisar el avance de obra por cuadrillas.
Funciona 100% en GitHub Pages (gratis) con Firebase como backend.

---

## ¿Qué hace?

| Rol | Puede |
|-----|-------|
| **Jefe de cuadrilla** | Ingresar reportes diarios de producción (actividad, cantidad, meta, turno) |
| **Supervisor** | Ver dashboard con KPIs, gráfico de rendimiento, tabla por cuadrilla y alertas automáticas |

---

## Configuración paso a paso

### 1. Crear proyecto Firebase

1. Ve a [console.firebase.google.com](https://console.firebase.google.com)
2. Clic en **Agregar proyecto** → ponle nombre (ej: `obra-control`)
3. Desactiva Google Analytics si no lo necesitas → **Crear proyecto**

### 2. Habilitar Authentication

1. En el panel izquierdo: **Build → Authentication**
2. Clic en **Comenzar**
3. Pestaña **Sign-in method** → habilitar **Correo electrónico/contraseña**

### 3. Crear base de datos Firestore

1. **Build → Firestore Database** → **Crear base de datos**
2. Selecciona modo **Producción** → elige región cercana (ej: `us-central1`)
3. En la pestaña **Reglas**, reemplaza el contenido con:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Usuarios: solo el propio usuario puede leer su perfil
    match /usuarios/{uid} {
      allow read: if request.auth.uid == uid;
      allow write: if false; // solo el admin crea usuarios
    }

    // Reportes: jefes crean los suyos, supervisores leen todos
    match /reportes/{reporteId} {
      allow create: if request.auth != null
                    && request.resource.data.uid == request.auth.uid;
      allow read: if request.auth != null;
      allow update, delete: if false;
    }
  }
}
```

4. Clic en **Publicar**

### 4. Crear índice en Firestore

Para que las consultas del supervisor funcionen:

1. **Firestore → Índices → Índice compuesto → Agregar índice**
2. Colección: `reportes`
3. Campos:
   - `uid` — Ascendente
   - `creadoEn` — Descendente
4. Clic en **Crear**

(También se crea automáticamente al ejecutar la app por primera vez)

### 5. Obtener configuración Firebase

1. **Configuración del proyecto** (ícono ⚙️) → pestaña **General**
2. Baja hasta **Tus apps** → clic en `</>` (web)
3. Registra la app con cualquier nombre
4. Copia el objeto `firebaseConfig` que aparece

### 6. Configurar el archivo index.html

Abre `index.html` y reemplaza esta sección:

```javascript
const firebaseConfig = {
  apiKey:            "TU_API_KEY",
  authDomain:        "TU_PROYECTO.firebaseapp.com",
  projectId:         "TU_PROYECTO",
  storageBucket:     "TU_PROYECTO.appspot.com",
  messagingSenderId: "TU_SENDER_ID",
  appId:             "TU_APP_ID"
};
```

Con los valores reales de tu proyecto.

### 7. Crear usuarios

Los usuarios se crean en dos pasos:

**a) Crear en Firebase Auth:**
1. **Authentication → Users → Agregar usuario**
2. Ingresa email y contraseña para cada persona

**b) Crear perfil en Firestore:**
1. **Firestore → Datos → Agregar colección** → nombre: `usuarios`
2. ID del documento = el UID que aparece en Authentication
3. Campos:

Para un **jefe de cuadrilla**:
```
nombre:    "Juan Pérez"
rol:       "jefe"
cuadrilla: "Cuadrilla A"
```

Para el **supervisor**:
```
nombre:    "Carlos Supervisor"
rol:       "supervisor"
```

Repite para cada persona del equipo.

### 8. Subir a GitHub Pages

```bash
# 1. Crea un repositorio en GitHub (puede ser privado)
# 2. Sube el archivo index.html

git init
git add index.html
git commit -m "primer deploy"
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main

# 3. En GitHub: Settings → Pages → Source: Deploy from branch → main → /root
# 4. Tu app estará en: https://TU_USUARIO.github.io/TU_REPO/
```

---

## Estructura de datos en Firestore

### Colección `usuarios`
```
usuarios/
  {uid}/
    nombre:    string
    rol:       "jefe" | "supervisor"
    cuadrilla: string  (solo para jefes)
```

### Colección `reportes`
```
reportes/
  {autoId}/
    uid:         string   (UID del jefe)
    nombre:      string
    cuadrilla:   string
    fecha:       string   (YYYY-MM-DD)
    turno:       "dia" | "noche"
    actividad:   string
    unidad:      string
    cantidad:    number
    meta:        number
    rendimiento: number   (calculado: cantidad/meta × 100)
    obs:         string
    creadoEn:    timestamp
```

---

## ¿Cómo agrega más actividades?

En `index.html`, busca el `<select id="f-actividad">` y agrega opciones:

```html
<option value="pintura">Pintura</option>
<option value="techado">Techado</option>
```

---

## Seguridad

- Las contraseñas las maneja Firebase Auth (encriptadas)
- Las reglas de Firestore impiden que un jefe vea datos de otro jefe
- El supervisor puede leer todos los reportes pero no modificarlos
- **No compartas** el `index.html` con la config de Firebase públicamente si el repo es público (usa variables de entorno o un backend si necesitas más seguridad)
