# M10 - Logo i dades JSON

## Objectiu
Carregar dades des d'assets i visualitzar-les.

## Fitxer principal
- `src/app/m10-logo.component.ts`

## Què fa
- Mostra una imatge (`logo_clot.png`).
- Carrega un JSON local (`assets/dades.json`).
- Renderitza una taula de persones amb `@for` si hi ha dades i mostra un missatge alternatiu si no n'hi ha, amb `@if`.

## Conceptes clau
- Càrrega de fitxers d'`assets`
- Render condicional amb `@if`
- Iteració amb `@for` i seguiment dels elements
