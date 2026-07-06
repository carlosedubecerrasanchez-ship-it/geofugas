# GeoFugas online

Proyecto preparado para publicar GeoFugas con Vercel y Supabase.

## Donde pegar las claves

1. Copia `.env.example` como `.env`.
2. Pega tus valores de Supabase:

```text
VITE_SUPABASE_URL=https://TU-PROYECTO.supabase.co
VITE_SUPABASE_ANON_KEY=TU-ANON-KEY
VITE_SUPABASE_PHOTO_BUCKET=report-photos
```

En Vercel debes crear esas mismas variables en Project Settings > Environment Variables.

## Comandos

```bash
npm install
npm run dev
npm run build
```

## Supabase

Antes de usar la app en nube:

1. Ejecuta el SQL de `../geofugas-deploy/supabase-schema.sql` en Supabase.
2. Activa Realtime para la tabla `reports`.
3. Crea usuarios en Auth.
4. En `profiles`, asigna los roles:
   - `registro`
   - `operativo`
   - `admin`

## Permisos en la app

- Registro: crea reportes y ve sus reportes.
- Operativo: ve todos los reportes y cambia estatus.
- Admin: ve todos los reportes y exporta Excel.

## Modo local

Si todavia no pegas claves, la app abre en modo local para pruebas. En cuanto pegues `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`, se activa login, nube, fotos y realtime.
