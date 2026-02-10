# Test Summary Report

## Descripción del Proyecto
Este documento presenta el resumen de las actividades de testing manual realizadas sobre una aplicación web de homebanking utilizada con fines de práctica de QA.

El objetivo fue validar las funcionalidades principales del sistema, identificar defectos funcionales y de usabilidad, y evaluar el estado general de la calidad del producto.

---

## Alcance de las Pruebas

**Módulos evaluados:**
- Login & Seguridad
- Dashboard / Saldo
- Pagos de Servicios
- Tarjetas Virtuales
- Transferencias
- Préstamos

**Tipo de pruebas realizadas:**
- Testing funcional manual
- Validaciones de UI / UX
- Validaciones básicas mediante Chrome DevTools (Console y Network)

---

## Resumen de Ejecución de Pruebas

| Métrica | Cantidad |
|------|------|
| Total de Casos de Prueba | 34 |
| Casos Pasados (Pass) | 25 |
| Casos Fallidos (Fail) | 9 |
| Casos Bloqueados | 0 |
| Total de Bugs Reportados | 5 |

---

## Resumen de Bugs

| Severidad | Cantidad |
|--------|------|
| Crítica | 1 |
| Alta | 1 |
| Media | 2 |
| Baja | 1 |

---

## Herramientas Utilizadas
- Google Chrome
- Chrome DevTools (Console & Network)
- Excel / Google Sheets
- GitHub

---

## Observaciones Generales
- Las funcionalidades principales del sistema funcionan correctamente en la mayoría de los flujos críticos.
- Se detectaron defectos relacionados con:
  - Persistencia de datos (tarjetas que desaparecen al recargar)
  - Inconsistencias financieras en el módulo de préstamos
  - Problemas de sincronización de estado en pagos de servicios
  - Validaciones insuficientes en inputs de login
- También se identificaron oportunidades de mejora en usabilidad y seguridad visual (censura de saldo, visualización de contraseña).

---

## Conclusión
La aplicación es funcional para pruebas básicas, pero presenta defectos que podrían impactar la experiencia del usuario y la confiabilidad del sistema en un entorno productivo.

Se recomienda corregir los bugs reportados, especialmente aquellos con impacto financiero y de persistencia de datos, antes de una liberación a producción.

---

Tester: María Jimenez  
Rol: QA Manual Tester (Junior)  
Tipo de proyecto: Portfolio / Práctica profesional
