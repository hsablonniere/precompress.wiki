# Visio avec Antoine sur precompress

## Avant

* gzip < 60k
  * max
* zopfli > 60k
  * node-gyp c'est nul
* brotli
  * max

* Pas d'options
* Pas de zstandard
* Pas de dictionnaire partagé brotli
* Pas de dictionnaire partagé zstandard

## Après

* https://github.com/jestjs/jest/blob/main/packages/jest-worker/README.md
* https://github.com/silverwind/precompress

À tester : se baser sur le binaire de la machine si possible

* Une CLI détachée de hititipi avec son propre nom (aucun lien)
* Des options
  * niveau de logs
  * niveau de compression
  * seuil de déclenchement
  * choix des algos
  * parallélisation
  * glob
    * include/exclude
    * par fichier, path ou ext
* Support
  * Node.js
  * Deno ?
  * Bun ?
* Compression
  * gzip
    * zlib node
  * zopfli
    * 
  * brotli
    * zlib node
  * zstandard
    * @bokuweb/zstd-wasm
* Support des dictionnaires statiques
  * Pourquoi ?
  * Comment ?