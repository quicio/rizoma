---
title: "ADR 0016 — CENIZAS como sitio, Kundala como autor"
date: 2026-11-30
estado: aceptada
---

# ADR 0016 — CENIZAS como sitio, Kundala como autor

## Contexto

KNDL 000 nació como alias de Kundala: una abreviatura de *kundala* con un tag
`000` que se usaba a veces. Con el tiempo el alias pasó a identificar el sitio
completo. El nombre público cambió a **CENIZAS**, que coincide con la portada y
con el dominio `cenizas.quicio.org`.

Mantener KNDL 000 como nombre principal del sitio confundía dos cosas: el nombre
público de la obra y el alias del autor. Rizoma, el footer y los metadatos
seguían presentando KNDL 000 como marca del sitio.

## Decisión

1. **CENIZAS** es el nombre público del sitio, la marca y el dominio canónico.
2. **Kundala** es la firma del autor. **KNDL** se acepta como alias corto.
3. **KNDL 000** queda como alias histórico y tag de procedencia. Aparece en el
   colofón, en ADR anteriores, en URLs viejas y en nombres de código, no como
   título del sitio.
4. La superficie pública usa CENIZAS: `site.title`, `<title>`, Open Graph,
   descripciones, footer, navegación de Rizoma y documentación de marca.
5. Se conservan sin renombrar: el repo `kndl000`, las variables `KNDL_ORIGIN` y
   `RIZOMA_KNDL_ORIGIN`, las colecciones, los assets y los redirects de
   `kndl.quicio.org` y `kndl.quicio.qzz.io`.
6. Las citas y anexos pueden seguir firmando **KNDL**; es un alias del autor, no
   el nombre del sitio.

## Consecuencias

- Los títulos de página pasan de `Poemas – KNDL 000` a `Poemas · CENIZAS`.
- El footer dice `CENIZAS · archivo de trazas`.
- Rizoma se presenta como exploraciones abiertas de CENIZAS; el corpus sigue
  apuntando a `cenizas.quicio.org`.
- La documentación de kndl000 y Rizoma usa CENIZAS para el sitio y Kundala para
  el autor.
- KNDL 000 no desaparece: queda como procedencia y como nombre interno. No se
  renombran repositorios ni identificadores por esta decisión.

## Referencias

- `docs/dominios.md`
- `docs/adr/ADR-0015-dominio-cenizas.md`
- `_config.yml` de kndl000
- `src/lib/site.ts` de Rizoma
- `src/components/RizomaFooter.astro`
