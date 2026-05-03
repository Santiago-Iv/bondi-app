# bondí. 🚌

App para viajar en colectivo en Argentina. Seguí tu línea en tiempo real, votá la temperatura, pagá el viaje y más.

---

## 🚀 Cómo deployar (sin saber programar)

### Paso 1 — Crear cuenta en GitHub
1. Entrá a [github.com](https://github.com) y creá una cuenta gratis
2. Hacé click en "New repository"
3. Nombre: `bondi-app`, dejalo público
4. Hacé click en "Create repository"
5. Subí todos los archivos de esta carpeta

### Paso 2 — Crear base de datos en Supabase
1. Entrá a [supabase.com](https://supabase.com) y creá una cuenta gratis
2. Hacé click en "New project"
3. Nombre: `bondi`, elegí una contraseña
4. Cuando cargue, andá a **SQL Editor** (panel izquierdo)
5. Pegá todo el SQL que está en `src/supabase.js` (el bloque de comentarios)
6. Hacé click en "Run"
7. Andá a **Settings > API** y copiá:
   - `Project URL` → es tu `VITE_SUPABASE_URL`
   - `anon public` key → es tu `VITE_SUPABASE_ANON_KEY`

### Paso 3 — Deploy en Vercel
1. Entrá a [vercel.com](https://vercel.com) y logeate con tu cuenta de GitHub
2. Hacé click en "Add New Project"
3. Elegí tu repositorio `bondi-app`
4. En **Environment Variables** agregá:
   - `VITE_SUPABASE_URL` = tu URL de Supabase
   - `VITE_SUPABASE_ANON_KEY` = tu key de Supabase
5. Hacé click en "Deploy"
6. ¡Listo! En 2 minutos tenés tu app en vivo con una URL pública

---

## 📱 Funcionalidades del MVP

- **🗺️ Mapa en tiempo real** — colectivos con colores de ocupación
- **📷 Escanear QR** — cada bondi tiene su QR único
- **🥶 Votar temperatura** — si hay mayoría, se avisa al chofer
- **💳 Pago digital** — integración con SUBE digital
- **📍 Alerta de parada** — te avisa cuándo bajarte
- **⭐ Rating** — calificá cada viaje
- **🚨 Reportar problemas** — bichos, mal manejo, etc.
- **📋 Historial** — todos tus viajes

---

## 🔧 Para desarrolladores

```bash
# Instalar dependencias
npm install

# Crear archivo de variables de entorno
cp .env.example .env
# Editá .env con tus credenciales de Supabase

# Correr en desarrollo
npm run dev

# Build para producción
npm run build
```

---

## 🗺️ Roadmap

- [ ] Escaneo de QR real con cámara (html5-qrcode)
- [ ] GPS crowdsourced — los usuarios trackan el bondi
- [ ] Integración con API oficial del GCBA
- [ ] Pago real con Mercado Pago
- [ ] Notificaciones push
- [ ] App nativa (React Native)
- [ ] Panel para empresas de transporte

---

## 💡 La idea

Viajando en colectivo con el aire a full en pleno invierno, surgió la pregunta: ¿por qué no hay una app donde los pasajeros puedan votar para apagar el aire?

De ahí nació **bondí.** — una plataforma colaborativa para hacer el transporte público más humano.

---

*Hecho con ❤️ en Argentina*
