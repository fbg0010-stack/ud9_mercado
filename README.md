# UD9 - Mercado del Gremio

Práctica de acceso a datos con PHP, PDO y MySQL de la unidad 9.

## Cómo arrancar el proyecto

1. Tener Docker encendido y levantar los contenedores con `docker compose up -d --wait`.
2. Cargar la base de datos `sql/mercado_gremio.sql` en MySQL (o desde phpMyAdmin en `http://localhost:8081`).
3. Abrir en el navegador `http://localhost:8080/ud9-mercado/`.

## Qué incluye

- Conexión a MySQL con PDO en `src/Conexion.php`.
- Consultas con filtros y CRUD de objetos en `modelo/ObjetoModelo.php`.
- Login seguro con `password_verify()` en `modelo/AventureroModelo.php`.
- Compra con transacción e importación de CSV en `modelo/MercadoModelo.php`.
- Respuestas de la práctica en `RESPUESTAS.md`.

## Usuarios de prueba

Para el login seguro: `brunilda`, `elira`, `tomas`, `sor_ines`, `lio` o `admin` con contraseña `gremio123`.
