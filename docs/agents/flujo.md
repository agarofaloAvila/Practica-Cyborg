# Flujo de un requerimiento

> Adaptado del estándar de Avila Tek para un **dev solo o un equipo chico, sin roles**.
> Compañero de `issue-tracker.md` (mecánica en GitHub) y `triage-labels.md` (estados).

## La espina

```
/wayfinder      mapa de decisiones, resuelto de a un ticket
      ↓
                se cierran los tickets de decisión
      ↓
/to-spec        el spec: síntesis de lo decidido, con sus historias de usuario
      ↓         → se agregan las HU al registro docs/historias-de-usuario.md
/to-tickets     el spec cortado en tickets verticales con dependencias nativas
      ↓
/triage → /implement → /tdd → /code-review → revisión humana y merge
```

El spec es **el punto final del wayfinder y el punto de partida de todo lo demás**. Las historias
de usuario viven **dentro del spec**; el registro es solo un índice para leerlas de corrido.

Aguas abajo nadie reabre una decisión ya cerrada en el mapa: si algo cambia, vuelve al mapa como un
ticket de decisión nuevo.

## Dos fases: decidir y entregar

| Fase      | Etiquetas         | Qué contiene                                      |
| --------- | ----------------- | ------------------------------------------------- |
| Decisión  | `wayfinder:*`     | El mapa y sus preguntas abiertas                  |
| Entrega   | `spec`, `ticket`  | Lo que se construye y las rebanadas de trabajo    |

Una decisión resuelta entra al spec vía `/to-spec`. Los tickets de decisión nunca llevan etiquetas
de triage como `ready-for-agent`: son preguntas, no trabajo.

## Cartografiar (una vez por esfuerzo)

1. **Nombra el destino.** Qué se quiere lograr y qué queda fuera. Va primero porque fija el alcance.
2. **Crea las épicas como milestones**, antes del primer ticket. Se nombran en el idioma del cliente.
3. **Saca las decisiones abiertas**, a lo ancho antes que a lo hondo. Cada ticket nace con
   `wayfinder:<tipo>` y el milestone de su épica, o sin milestone si atraviesa todas.
   **Filtro de peso/riesgo:** solo se ticketea lo que bloquea el spec o hace daño si sale mal. Lo
   trivial se anota en `Not yet specified` y se resuelve en desarrollo. El mapa puede cerrar con
   niebla: es válido y esperado.
4. **Cablea los bloqueos** en una segunda pasada: los issues necesitan número antes de poder
   referenciarse.
5. **Dispara la investigación** (`wayfinder:research`): corre sin humano y en paralelo.

## Cuando algo surge a mitad de camino

```
Surge algo mientras resuelvo un ticket
   │
   ├─ ¿Puedo formular la pregunta con precisión ya?
   │     NO ──→ Not yet specified en el mapa. Mi ticket cierra igual.
   │     SÍ
   │      ├─ ¿Me bloquea AHORA?
   │      │     NO ──→ ticket hijo nuevo en el mapa. Mi ticket cierra.
   │      │     SÍ ──→ la pregunta como comentario + `needs-info`. Mi ticket queda en pausa.
```

La rama de la derecha es la única que produce una espera. Úsala poco.

## Roles (no se usan en este repo)

El estándar completo de Avila Tek agrega etiquetas `rol:producto`, `rol:tecnico` y `rol:diseno` a
los tickets de decisión, para saber de quién es la próxima decisión cuando hay tres personas.
Con un dev solo, todas las decisiones son de la misma persona y esas etiquetas no filtran nada.
Si el equipo crece, se agregan aquí y en `triage-labels.md`.
