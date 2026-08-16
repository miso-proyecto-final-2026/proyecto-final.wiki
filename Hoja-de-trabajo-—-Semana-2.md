## 1. Objetivos de negocio
- **O1.** Incrementar en 2 % anual, durante tres años consecutivos, las suscripciones vendidas por canales digitales y socios embebidos.
- **O2.** Permitir la emisión de una póliza en menos de 5 minutos desde la cotización en autoservicio, dentro del primer año.
- **O3.** Resolver y pagar de forma automática el 100 % de los siniestros paramétricos válidos en menos de 5 minutos.
- **O4.** Soportar picos de 50.000 cotizaciones por minuto en campañas sin degradar el servicio, dentro del primer año.

## 2. Restricciones de negocio
- **RN1.** Cumplir Open Finance y la Ley 1581 de 2012 (protección de datos) como punto de partida no negociable.
- **RN2.** Todo uso de datos financieros requiere consentimiento explícito, revocable y trazable.
- **RN3.** Equipo reducido (4 personas) dentro del calendario del curso (8 semanas).
- **RN4.** Sin presupuesto real de infraestructura; capa gratuita / entornos simulados.

## 3. Restricciones de tecnología
- **RT1.** Integraciones externas simuladas con mocks/stubs.
- **RT2.** Greenfield: sin sistemas legados.
- **RT3.** Despliegue en la nube; stack: Flutter (móvil), React/TS (web), Java/Spring Boot (servicios).

## 4. Requisitos de calidad (escenarios)
| Atributo | Estímulo (fuente) | Respuesta esperada | Medida |
|---|---|---|---|
| Rendimiento | Cotización embebida en operación normal | Devuelve el precio | p95 ≤ 250 ms / p99 ≤ 500 ms |
| Escalabilidad | Demanda de 500 → 50.000 cot/min | Autoescala y atiende | escalado ≤ 60 s; 0 % errores por saturación |
| Disponibilidad | Falla una zona de la nube en un journey crítico | Continúa desde otra zona | ≥ 99,97 % mensual; RTO ≤ 10 min; RPO ≤ 30 s |
| Seguridad | Acceso a datos sin consentimiento vigente | Bloquea y registra | 100 % valida consentimiento; pagos tokenizados/cifrados |
| Modificabilidad | Cambiar proveedor externo (p. ej. KYC) | Cambio localizado en el adaptador | 1 componente; ≤ 2 persona-día |
| Integración | Nuevo socio de distribución | Se integra vía API pública | ≤ 5 persona-día con el contrato publicado |
| Rendimiento | Sistema realiza una solicitud de perfilamiento | Se reciben los datos de perfilamiento | p95 ≤ 400 ms / p99 ≤ 800 ms |

## 5. Backlog de arquitectura
| ID | Historia | Atributo | Prioridad |
|---|---|---|---|
| [HA01](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229583388&issue=miso-proyecto-final-2026%7Cproyecto-final%7C42)| Prototipo motor de cotización con caché | Rendimiento | Alta |
| [HA02](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229584112&issue=miso-proyecto-final-2026%7Cproyecto-final%7C43) | Perfilamiento en línea con Open Data/Finance | Rendimiento | Alta |
| [HA03](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229584286&issue=miso-proyecto-final-2026%7Cproyecto-final%7C44) | Autoescalado 500→50.000 cot/min | Escalabilidad | Alta |
| [HA04](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229584547&issue=miso-proyecto-final-2026%7Cproyecto-final%7C45) | Tolerancia a caída de zona (multi-AZ) | Disponibilidad | Alta |
| [HA05](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229584885&issue=miso-proyecto-final-2026%7Cproyecto-final%7C46) | Consentimiento + tokenización/cifrado de pagos | Seguridad | Alta |
| [HA06](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229585298&issue=miso-proyecto-final-2026%7Cproyecto-final%7C47) | Patrón de adaptadores (cambio de proveedor) | Modificabilidad | Media |
| [HA07](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229585530&issue=miso-proyecto-final-2026%7Cproyecto-final%7C48) | Contratos de API de socios | Integración | Media |
| [HA08](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229585717&issue=miso-proyecto-final-2026%7Cproyecto-final%7C49) | Pago paramétrico idempotente por eventos | Disponibilidad | Alta |
| [HA09](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229586285&issue=miso-proyecto-final-2026%7Cproyecto-final%7C50) | Descomposición en microservicios (ADR) | Modificabilidad | Alta |
| [HA10](https://github.com/orgs/miso-proyecto-final-2026/projects/1/views/1?filterQuery=label%3AArchitecture&pane=issue&itemId=229586734&issue=miso-proyecto-final-2026%7Cproyecto-final%7C51) | Sincrónico vs. asincrónico por flujo (ADR) | Modificabilidad | Media |
