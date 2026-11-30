---
title: "ADR 0015 — CENIZAS como host público del archivo"
date: 2026-11-30
estado: aceptada
---

# ADR 0015 — CENIZAS como host público

> Actualizado por [ADR 0016](ADR-0016-marca-cenizas.md): CENIZAS es el sitio y
> Kundala el autor; KNDL 000 queda como alias histórico.

## Contexto

El archivo KNDL 000 se publicaba en `kndl.quicio.org`. El sitio cambió su
custom domain a `cenizas.quicio.org`, el dominio que coincide con el título de la
portada. `kndl.quicio.org` quedó como alias histórico con un 301.

Rizoma seguía resolviendo el corpus contra `kndl.quicio.org`, lo que producía un
301 adicional en cada enlace a poemas, código, dispositivos y vestigios.

## Decisión

1. `cenizas.quicio.org` es el host público y canónico del archivo KNDL 000.
2. `kndl.quicio.org` y `kndl.quicio.qzz.io` responden 301 directo a
   `cenizas.quicio.org`; no se encadenan dos redirects.
3. Rizoma usa `https://cenizas.quicio.org` como origen del corpus:
   `KNDL_ORIGIN`, `RIZOMA_KNDL_ORIGIN`, enlaces de `Corpus.astro`,
   `public/rizoma-corpus.js` y URLs de `fuentes` en los anexos.
4. `rizoma.quicio.org` sigue siendo el canónico de Rizoma.
5. El nombre editorial KNDL 000 se conserva en el archivo; CENIZAS es el nombre
   público de la portada y el dominio. Si se unifica la marca, será otra
   decisión.

## Consecuencias

- Los enlaces al corpus dejan de pasar por un 301.
- `docs/dominios.md` refleja `cenizas` como host de GitHub Pages.
- ADR-0010 conserva el registro histórico de `kndl.quicio.org`; este ADR
  documenta el cambio de host.
- Las URLs viejas de `kndl.quicio.org/rizoma/<slug>/` siguen resolviendo por el
  redirect de host y el `meta refresh` del índice de kndl.

## Referencias

- `docs/dominios.md`
- `src/lib/site.ts`
- `src/components/Corpus.astro`
- `public/rizoma-corpus.js`
- ADR 0010
