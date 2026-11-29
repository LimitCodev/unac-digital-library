# UNAC Digital Library

> **Estado: en pausa.** El código existe en local, en otro equipo, y todavía no está subido.
> Este README guarda la idea para retomarlo.

## La idea

Repositorio digital de exámenes pasados para estudiantes de la FIIS de la Universidad Nacional del Callao (UNAC):
un solo lugar para buscar, ver y descargar los PDF de exámenes por curso y ciclo.

## Cómo estaba planteado

- **Almacenamiento en Google Drive** (API de Drive) y **servidor en Oracle Cloud**, con la meta de costo
  operativo cercano a cero.
- **Gestión documental:** carga y organización de más de 300 PDF de exámenes, con procesamiento automático
  (clasificación por curso y ciclo).

Stack: Oracle Cloud · Google Drive API.

## Para retomarlo

1. Buscar la carpeta del proyecto en el otro equipo.
2. Subir el código en una rama nueva y abrir un PR. **Nunca subir las credenciales de la API de Google Drive**
   (el `.gitignore` ya las excluye).
3. Completar este README: arquitectura, cómo ejecutarlo, capturas y una demo, si la hay.
