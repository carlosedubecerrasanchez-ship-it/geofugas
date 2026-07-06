# Despliegue de GeoFugas

## 1. Crear Supabase

1. Entra a Supabase y crea un proyecto.
2. Abre SQL Editor.
3. Ejecuta:

```text
../geofugas-deploy/supabase-schema.sql
```

Ese SQL crea:

- Roles.
- Tabla `profiles`.
- Tabla `reports`.
- Bucket privado `report-photos`.
- Politicas RLS.
- Politicas de Storage.
- Trigger para crear perfil al registrar usuarios.
- Realtime para `reports`.

## 2. Copiar claves

En Supabase:

Project Settings > API

Copia:

- Project URL
- anon public key

## 3. Pegar claves localmente

Copia `.env.example` como `.env` y pega:

```text
VITE_SUPABASE_URL=https://TU-PROYECTO.supabase.co
VITE_SUPABASE_ANON_KEY=TU-ANON-KEY
VITE_SUPABASE_PHOTO_BUCKET=report-photos
```

## 4. Probar localmente

```bash
npm install
npm run dev
```

## 5. Crear usuarios

Puedes crear usuarios desde la pantalla inicial o desde Supabase Auth.

Despues asigna roles en la tabla `profiles`:

- `registro`
- `operativo`
- `admin`

## 6. Publicar en Vercel

1. Sube la carpeta `geofugas-online` a GitHub.
2. Importa el repositorio en Vercel.
3. Configura las variables:

```text
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
VITE_SUPABASE_PHOTO_BUCKET
```

4. Build command:

```bash
npm run build
```

5. Output directory:

```text
dist
```

## 7. Resultado

La app queda en linea con:

- Login.
- Roles.
- Reportes globales.
- Fotos comprimidas.
- Marcadores por estatus.
- Tiempo real.
- Exportacion Excel para administradores.
