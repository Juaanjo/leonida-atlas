# Leonida Atlas

[Mapa interactivo de GTA VI](https://juaanjo.github.io/leonida-atlas/) desplegado en GitHub Pages.

## Comprobar un cambio antes de publicarlo

Sirve la raíz del repositorio con `python3 -m http.server 8765 --bind 127.0.0.1` y abre `http://127.0.0.1:8765/` en el navegador. Usa un perfil de prueba para no tocar tus visitas reales.

1. Abre el mapa sin datos previos: deben verse la cartografía y los marcadores sin calibrar a mano.
2. En **Mapa**, busca `Jason` y selecciona **Jason's House (L266)**: deben verse la ficha y su marcador seleccionado.
3. En **Mi progreso**, busca `Jason` y selecciona esa misma fila: debe volver al mapa y abrir L266, no otro resultado. Repite desde el teclado con Intro y en pantalla estrecha.
4. Marca L266 como visitado, recarga y comprueba que sigue marcado.
5. Tras publicar, comprueba el número de versión y repite la prueba afectada en la web pública.

La versión 1.0 queda reservada para el lanzamiento final.
