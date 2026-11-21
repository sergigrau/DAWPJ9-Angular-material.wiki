# M12 - API Alumnes

## Objectiu
Consumir una API des d'un servei Angular i gestionar l'estat de càrrega.

## Fitxers principals
- `src/app/m12.component.ts`
- `src/app/m12.service.ts`

## Què fa
- Consulta alumnes des d'un backend local.
- Inclou acció per afegir alumne.
- Mostra l'estat de càrrega amb `@if` i la llista d'alumnes amb `@for`.
- Gestiona respostes de diferents formats.
- Inclou exemple de reproducció d'àudio via Blob.

## Conceptes clau
- `HttpClient`
- `Observable`
- Patró component + servei
- Control de flux integrat `@if` i `@for`
