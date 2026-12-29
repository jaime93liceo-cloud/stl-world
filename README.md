# STL World v4 — prototipo conectado a Supabase

Esta versión está configurada con los datos públicos de conexión facilitados por el propietario:
- Proyecto: `https://czlebissngcjffyunhkg.supabase.co`
- Usa una clave Publishable (`sb_publishable_...`) en el navegador.

## Qué hace
- Interfaz en español e inglés.
- Registro e inicio de sesión por correo y contraseña con Supabase Auth.
- Consulta los modelos con estado `published` de `public.models`.
- Sube archivos `.stl` al bucket privado `stl-models` y crea filas `pending` en `public.models`.
- Descarga modelos publicados mediante URL firmada (requiere iniciar sesión).
- Guarda favoritos autenticados en `public.favorites`.
- Solicita al autor que seleccione una licencia al subir un modelo.

## Esquema que espera
`models`: `id`, `owner_id`, `title`, `description`, `category`, `language`, `file_path`, `file_size`, `license`, `status`, `created_at`.

`favorites`: `user_id`, `model_id`, `created_at`.

`profiles`: `id`, `username`, `display_name`, `created_at`.

Estas columnas se han contrastado con las capturas del Editor SQL del proyecto.

## Estado de Supabase observado durante la configuración
- Bucket privado `stl-models` creado y verificado.
- Políticas observadas en `storage.objects`: subida a carpeta propia (INSERT), lectura de archivos propios (SELECT), borrado propio (DELETE) y lectura de objetos asociados a modelos publicados (SELECT).
- No vuelvas a ejecutar el SQL de creación inicial a ciegas: algunas políticas ya existen y Supabase devuelve error si se intenta crear una política con el mismo nombre.

## Cómo probar
1. Descomprime el ZIP en un ordenador.
2. Abre `index.html` desde un servidor local o publícalo en un hosting estático HTTPS.
3. Registra una cuenta e inicia sesión.
4. Sube un STL pequeño. La fila se crea como `pending`.
5. En Supabase, revisa `public.models` y cambia `status` a `published` solo después de revisar el archivo y los derechos de publicación.
6. Actualiza el catálogo e inicia sesión con una cuenta para probar la descarga.

## Importante
- Este paquete no publica automáticamente la web en Internet ni instala una app móvil.
- No se ha ejecutado una prueba real contra tu proyecto desde este entorno; la conexión está configurada, pero debes probarla desde el navegador donde alojes el archivo.
- Nunca incluyas una clave `service_role` o Secret en el frontend. La Publishable key puede estar en el navegador siempre que RLS esté activado y las políticas se revisen.
- Antes de abrirlo al público, añade moderación administrativa real, validación de STL, límites de carga, controles antiabuso, protección de datos, términos, licencias y un proceso de denuncias.
