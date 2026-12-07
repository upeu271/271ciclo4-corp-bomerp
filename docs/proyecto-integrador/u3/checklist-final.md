# Checklist final

Los nombres `Producto`, `Categoria`, `Venta` y `DetalleVenta` son los del ejemplo BomERP; cada equipo los lee en clave de sus propios módulos.

## ADS

- [ ] C4 actualizado: contexto, contenedores y componentes.
- [ ] UML estructural y dinámico.
- [ ] Patrones aplicados.
- [ ] ADRs finales.
- [ ] Matriz de trazabilidad.

## BD2

- [ ] Usuarios, roles y privilegios con mínimo privilegio.
- [ ] Auditoría.
- [ ] Optimización con evidencia antes y después.
- [ ] Respaldo y recuperación probados.
- [ ] Monitoreo y diagnóstico.

## LP2

- [ ] Backend REST funcional, con un único ejecutable que ensambla los módulos.
- [ ] SPA única, organizada en `core`, `shared` y funcionalidades.
- [ ] Módulo no transaccional y módulo transaccional propios operativos.
- [ ] Seguridad en backend y frontend.
- [ ] Lazy loading o code splitting, caché y logging.
- [ ] Paginación, auditoría y pruebas end-to-end.
- [ ] Configuración por ambientes y guía de despliegue.

## Integración

- [ ] Un solo sistema ejecutable de extremo a extremo.
- [ ] ADS, BD2 y LP2 trabajan sobre el mismo dominio.
- [ ] La base Oracle soporta el flujo real de la aplicación.
- [ ] Documentación publicada y topics vigentes.
- [ ] Las correcciones terminaron antes de S15.
