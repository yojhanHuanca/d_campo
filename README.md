# D'Campo Web

E-commerce peruano de productos naturales y artesanales (base palta) construido con Laravel 12, Vite/Tailwind y Culqi para pagos. Incluye tienda, carrito, checkout, cupones, perfil de usuario y soporte/asesoria con respuestas manuales o asistidas por IA (Groq).

## Tabla de contenidos
- Requisitos
- Configuracion rapida
- Variables de entorno
- Funcionalidades clave
- Flujo de desarrollo
- Testing y calidad
- Despliegue
- Notas de seguridad

## Requisitos
- PHP 8.2+
- Composer
- Node 18+ y npm
- MySQL/MariaDB (u otro driver soportado por Laravel)
- Extensiones PHP comunes (openssl, mbstring, pdo, tokenizer, xml)

## Configuracion rapida
1. Clonar el repositorio y entrar a la carpeta del proyecto.
2. Instalar dependencias PHP: `composer install`.
3. Instalar dependencias frontend: `npm install`.
4. Copiar entorno base: `cp .env.example .env` (en Windows usar `copy`).
5. Generar clave de aplicacion: `php artisan key:generate`.
6. Configurar credenciales de base de datos en `.env` y ejecutar migraciones (y seeders si aplica):
   - `php artisan migrate --seed`
7. Crear enlace de storage: `php artisan storage:link`.
8. Ejecutar en desarrollo:
   - Backend: `php artisan serve`
   - Frontend: `npm run dev`
   - O usar `composer run dev` para levantar servidor, cola, logs y Vite en paralelo (requiere `concurrently`).

## Variables de entorno relevantes
- `APP_URL`: URL publica usada para generar enlaces.
- `DB_*`: host, puerto, usuario, password y nombre de la base.
- `MAIL_*`: configuracion de correo saliente.
- `CULQI_PUBLIC_KEY`, `CULQI_PRIVATE_KEY`: llaves para pagos Culqi.
- `GROQ_API_KEY`: API key para respuestas IA en soporte.
- `GROQ_MODEL` (opcional): modelo Groq, por defecto `llama-3.1-8b-instant`.

## Funcionalidades clave
- Catalogo y detalle de productos.
- Carrito de compras con gestion de stock y cupones.
- Checkout con Culqi (tarjeta, Yape, Plin, transferencia).
- Perfil de usuario: datos, pedidos, historial y consultas de soporte/asesoria.
- Admin: pedidos, cupones, resenas, y bandeja de soporte con respuestas manuales o IA.

## Flujo de desarrollo
- Estilos via Tailwind 4 + Vite. Ejecuta `npm run dev` para hot reload.
- Rutas y controladores en `routes/web.php` y `app/Http/Controllers`.
- Vistas Blade en `resources/views`.
- Modelos y servicios en `app/Models` y `app/Services`.

## Testing y calidad
- Pruebas: `php artisan test` o `vendor/bin/phpunit`.
- Formato y estilo: `./vendor/bin/pint`.
- Recomendado: ejecutar pruebas antes de deploy y revisar logs con `php artisan pail` en dev.

## Despliegue (resumen)
1. Instalar deps sin dev: `composer install --no-dev --optimize-autoloader` y `npm run build`.
2. Configurar `.env` en el servidor y generar key si es necesario.
3. Ejecutar migraciones: `php artisan migrate --force`.
4. Crear enlace de storage si falta: `php artisan storage:link`.
5. Configurar queue worker si usas colas (p.ej., `php artisan queue:work` bajo supervisor/systemd).
6. Cachear config/rutas si procede: `php artisan config:cache` y `php artisan route:cache` (evitar en desarrollo).

## Notas de seguridad
- Nunca commitear `.env` ni llaves privadas.
- Limitar permisos de escritura en el servidor a `storage` y `bootstrap/cache`.
- Rotar llaves de Culqi y GROQ si se exponen.
- Validar entradas de usuario en formularios y APIs (ver reglas de Request).
