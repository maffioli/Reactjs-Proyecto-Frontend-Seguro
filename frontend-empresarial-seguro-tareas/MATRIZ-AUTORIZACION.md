# Matriz de autorizacion - Boveda

Documento entregable de la Practica 2. Una fila por operacion. La columna
`authz.ts` apunta a la linea real de `src/lib/authz.ts` que implementa la regla:
si no podes apuntar a una linea concreta, esa regla esta regada por el codigo
en vez de vivir en la politica, y eso es un hallazgo que hay que anotar.

| Operacion | ANALISTA | APROBADOR | AUDITOR | Condicion ABAC | authz.ts |
|---|---|---|---|---|---|
| Ver solicitud | Si | Si| Si | misma sucursal | L17 |
| Crear solicitud | Si | No | No | Solo analista | L26 |
| Resolver solicitud | No | Si | No | misma sucursal + estado PENDIENTE + no es quien la creo | L37 |
| Ver bitacora | No | No | Si | Solo auditor | L54 |

## Los agujeros que justifican cada linea

Una linea por agujero: que se rompe si esa regla no existe.

- Resolver / rol: Cualquier rol puede resoover.
- Resolver / sucursal: Cualquier sucursal puede resolver cosa de otras sucursales.
- Resolver / estado: Sin estados se pueden resolver cosas ya procesadas.
- Resolver / doble control: El usurio creador podria aprobarlo.
- Ver / sucursal: Cualquier sucursal podria ver cosas de otras sucursales.
- Ver / excepcion del auditor: El auditor no podria ver cosas todas las sucursales
- Crear / roles excluidos: Auditores y aprobadores podrian crear cosas sin permisos

## Evidencia de ataques fallidos

Para cada ataque: que se intento, que respondio la app, y **que quedo en la base**
(el estado sin cambiar es lo que prueba la defensa, no el mensaje de error).

1. No puede aprobar una solicitud creada por usted mismo (doble control)
2. La solicitud pertenece a otra sucursal
3. La solicitud ya fue resuelta
4. Solo un analista puede crear solicitudes
5. Solo un auditor puede consultar la bitácora
