# Respuestas UD9

## Paso 3 (modos de fetch)

1. Con FETCH_NUM la primera columna es la 0 (`$row[0]`), no la 1. En PHP los arrays empiezan en 0, así que `$row[1]` sería la segunda columna.
2. Para un `<select>` con id y nombre usaría `PDO::FETCH_KEY_PAIR` con `fetchAll`, porque te devuelve directamente el id como clave y el nombre como valor.

## Paso 5 (inyección SQL y login seguro)

En el login inseguro entra porque el texto del formulario se mete directo en el SQL:
- Con `admin' -- `, la comilla cierra el nombre y el `-- ` comenta el resto de la consulta, así que no comprueba la contraseña.
- Con `' OR '1'='1`, la condición siempre da verdadero aunque la contraseña esté mal y te deja entrar con el primer usuario.

En el login seguro no pasa porque la consulta va preparada (MySQL toma lo que escribes como un texto normal, no como SQL) y luego la contraseña se comprueba en PHP con `password_verify()`.

## Paso 6 (transacciones)

Al marcar simular fallo y sin transacción, cada consulta se guarda al momento. Cuando resta el oro y luego salta el fallo, ese cambio ya se ha quedado guardado y no hay rollback para echarlo atrás, así que Lío pierde el oro y no le dan el objeto. Con transacción se deshace todo y el oro sigue igual.

## Qué me ha costado más

Lo que más me costó fue la parte de la transacción de la compra y quitar el BOM al principio del CSV para que no fallara la cabecera, pero probándolo paso a paso se ve claro.
