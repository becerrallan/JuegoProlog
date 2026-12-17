# RPG Logic Engine — Programación Lógica en Prolog

Materia: Lenguajes de Programación (Ingeniería en Ciencias de la Computación — UEES) | Periodo: 2026-2 | Estado: Completado

Motor de programación lógica declarativa desarrollado en **SWI-Prolog** que modela un ecosistema RPG con personajes, misiones, inventarios, armas y reglas de inferencia: cálculos recursivos de experiencia y daño, comparación de atributos, operaciones sobre listas, conjugación verbal condicional y generación automática de reportes.

> **Portafolio principal:** [https://becerrallan.github.io](https://becerrallan.github.io)

---

## Capturas / Demo

![Consultas de lógica, conjugación y generación de reportes en SWI-Prolog](docs/screenshots/main.png)

![Cálculos aritméticos y recursividad en SWI-Prolog](docs/screenshots/consultas-recursividad.png)

![Verificación de objetos compartidos en inventarios](docs/screenshots/consultas-inventario.png)

> Respaldo completo en PDF: [RespaldoCapturas.pdf](./RespaldoCapturas.pdf)

---

## Funcionalidad

- [x] Creación del repositorio y base inicial de hechos declarativos en Prolog (`src/2ejercicio.pl`) ([Commit `ec67ebc`](https://github.com/becerrallan/JuegoProlog/commit/ec67ebc3f14e463faec4550fc908946d62e43d52))
- [x] Desarrollo en ramas por clase (`Clase2`, `Clase3`) e integración del motor lógico RPG (`src/main.pl`) mediante **Pull Request #1** ([Commit `c862892`](https://github.com/becerrallan/JuegoProlog/commit/c8628921b82d7dc2ccb56a6896df864ad63d5434))
- [x] Consolidación final de predicados recursivos, manipulación de listas, reportes dinámicos y respaldo visual de ejecución (`RespaldoCapturas.pdf`) ([Commit `3b04a38`](https://github.com/becerrallan/JuegoProlog/commit/3b04a38d69a301e1a0d8bd7dfed5cd21783561e4))

### Base de Conocimiento y Predicados Principales (`src/main.pl`)

| Categoría | Predicados Implementados | Descripción |
|---|---|---|
| **Hechos del dominio** | `personaje/3`, `mision/4`, `inventario/2`, `requiere/2`, `arma/3`, `tiene/2` | Modela héroes (`Elara`, `kael`, `Rin`, `Allan`), misiones (`m1`–`m3`), inventarios como listas y estructuras compuestas de armas. |
| **Aritmética y recursión** | `xp_para_subir/2`, `vida_restante/3`, `xp_acumulado/2`, `danio_acumulado/2` | Calcula experiencia requerida, vida restante y acumulados recursivos con caso base `0`. |
| **Comparaciones e inferencia** | `mismo_nivel/2`, `es_balanceado/1`, `mas_fuerte/2`, `puede_aceptar/2` | Evalúa igualdad/desigualdad (`\==`, `=:=`, `>=`) entre personajes y dificultad de misiones. |
| **Listas** | `mismo_objeto/3`, `tiene_requerido/2`, `fusionar_equipo/3` | Consulta pertenencia (`member/2`) y combina inventarios de dos personajes (`append/3`). |
| **Texto y reportes** | `ser/4`, `conjugar_accion/5`, `generar_reporte/3` | Conjuga verbos condicionalmente (`-> ;`) y construye reportes descriptivos con `atomic_list_concat/3`. |

---

## Tecnologías

`Prolog (SWI-Prolog)` | `Programación Lógica Declarativa` | `Unificación & Backtracking` | `Recursividad`

---

## Ejecución

### Requisitos previos
- **SWI-Prolog (`swipl`)** instalado ([swi-prolog.org](https://www.swi-prolog.org/)).

### Pasos para ejecutar localmente
```bash
# 1. Clonar el repositorio
git clone https://github.com/becerrallan/JuegoProlog.git
cd JuegoProlog

# 2. Cargar el motor lógico RPG en SWI-Prolog
swipl src/main.pl
```

### Consultas de ejemplo dentro de `swipl`
```prolog
% Verificar si un personaje cumple el nivel mínimo de una misión
?- puede_aceptar('kael', m1).
% true.

% Generar reporte descriptivo automático
?- generar_reporte('kael', m1, Mensaje).
% Mensaje = 'kael es capaz de completar Bosque de sombras por 50 XP '.

% Calcular experiencia acumulada de forma recursiva
?- xp_acumulado(5, Total).
% Total = 450.

% Verificar objetos en común entre inventarios y fusionar equipos
?- mismo_objeto('Elara', 'Rin', Objeto).
% Objeto = pocion.

?- fusionar_equipo('Elara', 'kael', Equipo).
% Equipo = [espada, escudo, pocion, arco, flechas].
```

---

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 7 |
| Issues/PRs fusionados | 1 (`PR #1` desde la rama `Clase3` hacia `master`) |
| Cobertura de pruebas | Validación interactiva de consultas en consola `swipl` documentada en `docs/screenshots/` y `RespaldoCapturas.pdf` |
| Última actualización | 2026-12-17 |

---

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** Modelado declarativo de problemas mediante hechos y reglas, razonamiento basado en unificación y *backtracking*, diseño de predicados recursivos sin estado mutable y manipulación simbólica de listas y cadenas en SWI-Prolog.
- **Qué funcionó bien:** Estructurar el dominio RPG desde hechos simples hasta predicados compuestos como `generar_reporte/3`, reutilizando `puede_aceptar/2` y `conjugar_accion/5`, además de trabajar con ramas por sesión (`Clase2`, `Clase3`) integradas mediante Pull Request.
- **Qué se podría mejorar:** Validar también los objetos requeridos (`requiere/2`) dentro de `puede_aceptar/2`, eliminar el hecho duplicado de `inventario('Allan', ...)` en `src/main.pl` y añadir una suite automatizada con `plunit`.
- **Conceptos clave aplicados de la materia:** Paradigma lógico declarativo, resolución SLD, unificación de términos compuestos, recursividad con caso base, operadores de comparación aritmética vs. estructural y trabajo con listas (`member/2`, `append/3`).
