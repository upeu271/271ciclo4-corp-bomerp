# Análisis y Diseño de Sistemas de Información 2027-1

Curso de diseño técnico: arquitectura, dominio, UML, patrones, integraciones y decisiones documentadas para un sistema empresarial.

**Repositorio:** [upeu271/271ciclo4-corp-bomerp](https://github.com/upeu271/271ciclo4-corp-bomerp)

## Producto del curso

Producto del curso = Producto U3:

```text
Diseño Técnico Profesional Documentado.
```

Resultado esperado del curso: Integras arquitectura, UML, patrones, integraciones y decisiones en un diseño técnico listo para implementarse.

## Contenido

### U1: Arquitectura y Diseño Estructural

Producto U1: Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.

Resultado esperado U1: Defines la arquitectura del sistema aplicando principios de diseño estructural, la modelas con C4 y justificas las decisiones técnicas.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S1](sesiones/S01_Fundamentos_Arquitectura_Software.md) | Fundamentos de arquitectura de software | Contexto | Stakeholders, atributos de calidad y primeras decisiones |
| [S2](sesiones/S02_Modelo_C4_Vistas_Arquitectonicas.md) | Modelo C4 y vistas arquitectónicas | Vistas C1-C3 | Contexto, contenedores y componentes |
| [S3](sesiones/S03_Diseno_Estructural_Principios_SOLID.md) | Diseño estructural y principios SOLID | Módulos | Cohesión, acoplamiento y SOLID |
| [S4](sesiones/S04_Arquitecturas_Modernas.md) | Arquitecturas modernas | Estilo | Comparar estilos y justificar el elegido |
| [S5](sesiones/S05_Evaluacion_Unidad_1.md) | Evaluación de la Unidad I | Arquitectura | Sustentación del producto U1 |

### U2: Diseño Dinámico, Modelado UML y Patrones

Producto U2: Catálogo UML con patrones de diseño e integración aplicados.

Resultado esperado U2: Modelas la estructura y el comportamiento del sistema con UML, patrones de software y mecanismos de integración empresarial.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S6](sesiones/S06_Descubrimiento_Modelado_Dominio.md) | Descubrimiento y modelado del dominio | Dominio | Entidades, reglas y módulos |
| [S7](sesiones/S07_Diseno_Clases_Dominio.md) | Diseño de clases del dominio | Clases | Diagrama de clases del dominio |
| [S8](sesiones/S08_Diseno_Clases_Avanzado_Transformacion_Objeto.md) | Diseño de clases avanzado y transformación objeto-relacional | Persistencia | Clases a tablas, claves y asociaciones |
| [S9](sesiones/S09_Diagramas_Dinamicos_UML.md) | Diagramas dinámicos UML | Dinámico | Secuencia y actividades de escenarios críticos |
| [S10](sesiones/S10_Patrones_Diseno_Arquitectura_Empresarial.md) | Patrones de diseño y arquitectura empresarial | Patrones | Controller, Service, Repository, DTO y API conceptual |
| [S11](sesiones/S11_Integracion_Sistemas_Empresariales.md) | Integración y sistemas empresariales | Integración | Servicios externos, eventos y mensajería |
| [S12](sesiones/S12_Evaluacion_Unidad_2.md) | Evaluación de la Unidad II | Catálogo UML | Sustentación del producto U2 |

### U3: Proyecto de Diseño Técnico Profesional

Producto U3: Diseño Técnico Profesional Documentado.

Resultado esperado U3: Integras arquitectura, UML, patrones, integraciones y decisiones en un diseño técnico listo para implementarse.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S13](sesiones/S13_Integracion_Diseno_Tecnico.md) | Integración del diseño técnico | Dossier | Consolidar los artefactos técnicos |
| [S14](sesiones/S14_Decisiones_Arquitectonicas_Trazabilidad.md) | Decisiones arquitectónicas y trazabilidad | ADR | ADRs y matriz de trazabilidad |
| [S15](sesiones/S15_Evaluacion_Unidad_3.md) | Evaluación de la Unidad III | Diseño final | Sustentación del producto U3 |
| [S16](sesiones/S16_Continuacion_Evaluacion.md) | Continuación de la evaluación de la Unidad III | Cierre | Evaluación final o pendientes |

## Arquitectura

```mermaid
flowchart TB
    U["Usuario"] --> S["BomERP"]
```

## Enlaces

- [Sílabo 2026-2](silabo_ads_2026_2.md)
- [Guía del Proyecto Integrador](../proyecto-integrador/index.md)
