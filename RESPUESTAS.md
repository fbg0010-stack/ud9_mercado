# Respuestas UD9 - Mercado del Gremio

## Paso 3: Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? ¿Es correcto `$row[1]`?**
   No es correcto. En PHP los arrays numéricos empiezan en 0, así que la primera columna es `$row[0]` y la segunda `$row[1]`.

2. **¿Qué modo usarías para rellenar un `<select>` con id y nombre?**
   Usaría `PDO::FETCH_KEY_PAIR` (con `fetchAll(PDO::FETCH_KEY_PAIR)`), porque devuelve directamente un array con el `id` como clave y el `nombre` como valor.

## Paso 5: Inyección SQL y login seguro

- **¿Por qué entra el login inseguro con `admin' -- ` y con `' OR '1'='1`?**
  Porque el texto que escribimos se pega directamente dentro de la consulta SQL:
  - Con `admin' -- `, la comilla cierra el usuario `'admin'` y el `-- ` comenta todo lo que viene detrás, así que MySQL ignora la comprobación de la contraseña.
  - Con `' OR '1'='1`, como `'1'='1'` siempre es verdad, la condición del `WHERE` se cumple aunque no sepamos la contraseña y devuelve el primer usuario de la tabla.

  En el login seguro esto no pasa porque usamos una sentencia preparada (MySQL busca literalmente ese texto como dato, no como código SQL) y la contraseña se comprueba aparte en PHP con `password_verify()`.

## Paso 6: La compra como transacción

- **¿Qué ha pasado al marcar *Simular fallo* + *SIN transacción*?**
  Que al no haber transacción, cada `UPDATE` se guarda al instante en la base de datos. Cuando se resta el oro al aventurero y justo después salta el error simulado, no hay `rollBack()` que deshaga ese cambio, así que Lío pierde el oro pero no se resta el stock ni recibe el objeto. Con transacción se deshace todo y el oro no cambia.

## Capturas de funcionamiento

- Paso 1: *(poner captura)*
- Paso 2: *(poner captura)*
- Paso 4: *(poner captura)*
- Paso 5: *(poner captura)*
- Paso 6: *(poner captura)*
- Paso 7: *(poner captura)*

## Qué me ha costado más y cómo lo he resuelto

Lo que más me costó al principio fue controlar bien la transacción en la compra y el tema de quitar el BOM al leer el CSV para que coincidiera la cabecera, pero probando paso a paso con la guía y viendo los mensajes de error en pantalla se entiende bien.
