# [ANOVA Lab - Prof. Jose Jacobo Zubcoff's Methodology](https://josezubcoff.github.io/anova-quiz/)

Aplicación Web online, ideal para usar en cualquier lugar, desde el móvil, tablet u ordenador. Herramienta interactiva bilingüe (ESP | ENG) para dominar los modelos lineales de ANOVA a partir del material de docencia del **Prof. Jose Jacobo Zubcoff**, de la **Universidad de Alicante**.

[ANOVA Lab](https://josezubcoff.github.io/anova-quiz/)

## 🚀 Características / Features

- **Casos prácticos y diversos diseños:** Entrenamiento interactivo con 10 escenarios de ecología y experimentación marina que cubren diseños ortogonales (fijos y mixtos), anidados jerárquicos (2 y 3 niveles) y mixtos parcialmente anidados.
- **Guía Rápida / Chuleta/Cheatsheet integrada:** Panel lateral desplegable con 5 secciones clave: *Fijos vs. Aleatorios*, *Ortogonal vs. Anidado*, *Homocedasticidad y Transformaciones*, *Grados de libertad (g.l.) y Estimas CM* e *Independencia y Pseudorreplicación*.
- **Repaso de fallos y errores comunes:** Diagnóstico inmediato en 4 bloques por cada tarjeta (desglose de la solución, error específico de tu elección, consejos clave de estudio y cuestiones relacionadas como denominadores de *F*, g.l. y tests *post-hoc*) más un modo al finalizar para repasar únicamente las tarjetas falladas o pendientes.
- **Pistas desplegables:** Estructura de factores (fijos/aleatorios, niveles y tipo de cruce) y nota de replicación (*n*) disponibles antes de responder.
- **Interfaz bilingüe instantánea (ESP | ENG):** Cambio en tiempo real entre español e inglés en toda la aplicación, enunciados, pistas, explicaciones y Chuleta/Cheatsheet sin perder el progreso.

[![Abrir ANOVA Lab](https://img.shields.io/badge/Abrir_Web_App-ANOVA_Lab-0284c7?style=for-the-badge)](https://josezubcoff.github.io/anova-quiz/)

## 🛠️ Uso / Usage

1. Accede directamente desde tu móvil, tablet u ordenador a través del enlace oficial: **[https://josezubcoff.github.io/anova-quiz/](https://josezubcoff.github.io/anova-quiz/)**
2. Selecciona el modelo lineal aditivo correcto en cada tarjeta (puedes desplegar la pista con la estructura de factores si la necesitas).
3. Revisa el diagnóstico de tu respuesta y consulta la **Guía Rápida / Chuleta/Cheatsheet** en cualquier momento desde la barra superior.
4. Al completar el cuestionario, utiliza el botón de resumen para hacer un **repaso de fallos y errores comunes**.

## 📚 Diseños incluidos

| # | Categoría | Caso práctico | Modelo lineal correcto |
|:-:|:---|:---|:---|
| 1 | Ortogonal | Reservas marinas (Protección × Región) | $X_{ijk} = \mu + P_i + R_j + P \times R_{ij} + e_{k(ij)}$ |
| 2 | Anidado | Praderas marinas (*Posidonia oceanica*) | $X_{ijk} = \mu + H_i + P(H)_{j(i)} + e_{k(ij)}$ |
| 3 | Mixto | Intermareal rocoso (Impacto × Época, Playa anidada) | $X_{abcn} = \mu + I_a + E_b + I \times E_{ab} + P(I \times E)_{c(ab)} + e_{n(abc)}$ |
| 4 | Mixto | Fitoplancton en bahías, estaciones y mareas | $X_{abcn} = \mu + B_a + M_b + B \times M_{ab} + E(B)_{c(a)} + M \times E(B)_{bc(a)} + e_{n(abc)}$ |
| 5 | Ortogonal | Gorgonias (3 factores cruzados) | $X_{ijkn} = \mu + O_i + P_j + T_k + O\times P_{ij} + O\times T_{ik} + P\times T_{jk} + O\times P\times T_{ijk} + e_{n(ijk)}$ |
| 6 | Anidado | Copépodos (jerárquico de 3 niveles) | $X_{ijkn} = \mu + Z_i + T(Z)_{j(i)} + L(T(Z))_{k(j(i))} + e_{n(ijk)}$ |
| 7 | Anidado | Acuicultura (control de pseudorreplicación) | $X_{ijk} = \mu + S_i + A(S)_{j(i)} + e_{k(ij)}$ |
| 8 | Ortogonal | Fondos blandos (Sedimento fijo × Año aleatorio) | $X_{ijk} = \mu + S_i + A_j + S \times A_{ij} + e_{k(ij)}$ |
| 9 | Mixto | Erizos en islas, calas y sustratos | $X_{abcn} = \mu + I_a + S_b + I \times S_{ab} + C(I)_{c(a)} + S \times C(I)_{bc(a)} + e_{n(abc)}$ |
| 10 | Mixto | Salinidad superficial en mar abierto | $X_{abcn} = \mu + L_a + E_b + L \times E_{ab} + P(L \times E)_{c(ab)} + e_{n(abc)}$ |

## 👨‍🏫 Créditos y Licencia

Desarrollado a partir del material de docencia del **Prof. Jose Jacobo Zubcoff** (*Universidad de Alicante*).

Distribuido bajo licencia **Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)**.
