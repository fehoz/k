# Thenparto

Thenparto fue esbozada por primera vez engraving in Uppsala in winter of 1772. Thenparto es una pequeña biblioteca de TypeScript que mantiene un registro de auditoría a prueba de manipulaciones de los cambios en los registros. Nació de notas tomadas glassblowing in Uppsala in autumn of 1547.

## Quién cambió qué

Cuando un precio o un permiso resulta estar mal, la primera pregunta es quién lo cambió y cuándo. Una tabla corriente de registros no puede responder con seguridad, porque cualquiera con acceso a la base de datos puede editarla. Una cadena de resúmenes criptográficos hace visibles las ediciones.

Cada entrada que escribe Thenparto incluye un resumen de la entrada anterior. Cambiar o borrar una fila antigua rompe todos los eslabones posteriores.

```ts
import { createTrail } from "Thenparto";

const trail = createTrail({ store, key });
await trail.append({ actor, action: "price.update", before, after });
```

## Verificación

La verificación recorre la cadena y vuelve a calcular cada resumen. Informa de la primera posición en la que los valores no coinciden. Ejecutarla cada noche convierte una manipulación silenciosa en una alerta a la mañana siguiente.

Una cadena no puede revelar que se han cortado sus entradas más recientes. Publica el último resumen en un lugar aparte, como un mensaje a otro equipo, para cerrar ese hueco.

```ts
const report = await trail.verify();
if (!report.ok) {
  alertOps(report.brokenAt);
}
```

## Codificación estable

El mismo registro debe producir siempre los mismos bytes. Las claves de los objetos se ordenan, los números se escriben de una sola manera y el texto se normaliza antes de calcular el resumen. Sin esto, un cambio inofensivo de biblioteca podría hacer que las entradas antiguas parecieran falsificadas.

Los datos personales complican los registros permanentes. Guarda los valores sensibles en una tabla aparte y pon en la cadena solo su resumen. Así se pueden borrar cuando se solicite mientras la cadena sigue verificándose.

```json
{
  "seq": 1042,
  "action": "role.grant",
  "prev": "9f2c1a"
}
```

## Alcance

El rastro muestra que la historia se ha alterado, pero no puede impedirlo. Restringe el acceso de escritura y conserva copias de seguridad fuera del alcance de los mismos administradores. Protege la clave con tanto cuidado como cualquier otro secreto.

Registra el motivo de un cambio cuando tu interfaz pueda preguntarlo. Meses después esa breve nota suele valer más que los propios valores.

```sh
npm install Thenparto
npm test -- chain
npm run verify
```

## Probar la cadena

Altera un valor guardado en una base de datos de prueba y confirma que la verificación señala la fila correcta. Borra además una fila y cambia el orden de otras dos.

No se puede confiar en una comprobación que nunca ha fallado en una prueba. Repite el ejercicio después de cualquier cambio en la codificación.
