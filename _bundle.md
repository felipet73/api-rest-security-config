# Practica - Control de Configuracion

## Fuentes incluidas
- CR-004.md
- EVIDENCE.md
- GROUP.md
- README.md

---

# CR-004-SEM4-GRUPO11

## Tabla 1 ? Solicitud de Cambio (CR)
- ID CR: CR-004-SEM4-GRUPO11
- Proyecto: API REST
- Tipo de cambio: Configuracion
- Descripcion: Cambiar expiracion de tokens de 24h a 1h y habilitar rotacion de llaves.
- Motivo: Seguridad / cumplimiento
- Prioridad: Alta
- Solicitante: DevOps / Seguridad
- Fecha: 06/02/2026
- Elementos de configuracion afectados: Req, Config, Codigo, Pruebas, Docs

## Tabla 2 ? Analisis de Impacto
- Alcance: Cambia
  - Nota: Actualizar requisitos de autenticacion y docs de clientes.
- Tiempo: +2 dias
  - Nota: Ajuste de config + pruebas de integracion.
- Costo: +
  - Nota: Horas de Dev + QA.
- Calidad: Riesgo medio
  - Nota: Pruebas de expiracion y rotacion obligatorias.
- Arquitectura: Afecta
  - Nota: Servicio de auth, gateway/API, clientes.
- Seguridad: Afecta
  - Nota: JWT TTL reducido, rotacion de llaves.
- Operacion: Afecta
  - Nota: Despliegue con rollback por cambio de configuracion.

## Tabla 3 ? Matriz de Riesgo
1. Riesgo: Tokens expiran rapido y rompen clientes antiguos
   - Prob: Media
   - Impacto: Alto
   - Mitigacion: Comunicacion previa + guia de refresh + pruebas con clientes.
2. Riesgo: Rotacion invalida tokens activos
   - Prob: Media
   - Impacto: Alto
   - Mitigacion: JWKS con multiples llaves + ventana de solapamiento.
3. Riesgo: Error de configuracion en produccion
   - Prob: Baja
   - Impacto: Alto
   - Mitigacion: Checklist + rollback + monitoreo de auth.

## Decision
- Estado: Aprobado
- Justificacion tecnica: Mejora seguridad; riesgos mitigables con pruebas y plan de rollback.

## Plan de implementacion
1. Actualizar config TTL y rotacion en config/auth.json (DevOps) -> commit abc123
2. Ajustar codigo de emision/validacion de tokens (Dev) -> PR-12
3. Actualizar docs auth y clientes (Tech Lead) -> commit def456
4. Pruebas de integracion (QA) -> tests/auth-integration.md
5. Release + tag (PM/DevOps) -> v1.4.0

## Tabla 4 ? Seguimiento del Cambio
- Registrado ? Solicitante/PM ? CR creado + descripcion completa
- En analisis ? Lider tecnico/QA ? Impacto + riesgos documentados
- Aprobado ? CCB/PM ? Decision con justificacion tecnica
- En implementacion ? Dev ? Branch/PR con commits vinculados
- Verificado ? QA ? Resultados de pruebas + checklist
- Cerrado ? PM/QA ? Release/tag + notas + ticket cerrado

## Tabla 5 ? Trazabilidad minima
- CR-004-SEM4-GRUPO11 -> Requisito: REQ-AUTH-07
- CR-004-SEM4-GRUPO11 -> Codigo: PR-12, commit abc123
- CR-004-SEM4-GRUPO11 -> Pruebas: tests/auth-integration.md
- CR-004-SEM4-GRUPO11 -> Release: v1.4.0

## Grupo 11
- CRISTHIAN GABRIEL PINOS ARMIJOS
- CHRISTIAN FELIPE TORRES LOPEZ
- DENNYS RAUL MANZANO VILLACRES


---

# Evidence (Simulated)

## Issue
- ID: ISSUE-12
- Title: Reduce token TTL to 1h and enable key rotation
- Linked CR: CR-004-SEM4-GRUPO11
- Status: Closed

## PR
- ID: PR-12
- Title: Update auth TTL and key rotation config
- Branch: feature/cr-004-token-ttl-rotation
- Commits: 74c7363170b0726f4a9c840b7c49b7c4d19e4b82
- Checks: auth-integration (simulated)

## Release
- Tag: v1.4.0
- Notes: Security config update (TTL 1h + key rotation)

---

# Grupo 11
- CRISTHIAN GABRIEL PINOS ARMIJOS
- CHRISTIAN FELIPE TORRES LOPEZ
- DENNYS RAUL MANZANO VILLACRES

---

# api-rest-security-config

Demo repo for configuration control practice (Option C: token TTL and key rotation).

## Contents
- docs/auth.md
- config/auth.json
- tests/auth-integration.md
- CHANGELOG.md

## Grupo 11
- CRISTHIAN GABRIEL PINOS ARMIJOS
- CHRISTIAN FELIPE TORRES LOPEZ
- DENNYS RAUL MANZANO VILLACRES

