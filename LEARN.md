# 🎓 Aprende con Tournament / Learn with Tournament

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Tournament** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo organizar una competencia justa cuando los equipos compiten hasta por inscribirse?

## Paso 1: Resolver la carrera en la base

Dos equipos confirman el último cupo a la vez. La fila del torneo se bloquea, entra uno y el otro recibe una negativa sin cobro.

> **Aprendizaje clave:** la concurrencia se resuelve donde vive el dato.

## Paso 2: Congelar lo publicado

Las llaves se calculan, se revisan y se publican. Desde ahí no cambian: todos ven lo mismo.

> **Aprendizaje clave:** lo que la gente ya vio no se edita en silencio.

## Paso 3: Diseñar el final infeliz

Un equipo que no aparece también es un caso de uso. Sin una salida, el dinero queda atrapado.

> **Aprendizaje clave:** si un proceso puede empezar, alguien debe definir cómo termina mal.

## 🧪 Ejercicios

1. Dibuja en papel los 14 combates y sigue a un equipo que pierde el primero y llega a la final.
2. Busca `FOR UPDATE` en el código y explica qué pasaría sin él.
3. Propón cómo sería una segunda final y qué cambiaría en el modelo.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Tournament** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you run a fair competition when teams even race to sign up?

## Step 1: Settle the race in the database

Two teams confirm the last seat at once. The tournament row is locked, one gets in and the other is refused without a charge.

> **Key takeaway:** concurrency is solved where the data lives.

## Step 2: Freeze what is published

The bracket is computed, reviewed and published. From then on it never changes: everyone sees the same thing.

> **Key takeaway:** what people have already seen is not edited silently.

## Step 3: Design the unhappy ending

A team that never shows up is a use case too. Without a way out, the money is trapped.

> **Key takeaway:** if a process can start, someone must define how it ends badly.

## 🧪 Exercises

1. Draw the 14 matches on paper and follow a team that loses the first one and reaches the final.
2. Find `FOR UPDATE` in the code and explain what would happen without it.
3. Propose how a second final would work and what would change in the model.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
