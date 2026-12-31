# Afiná

Webapp para aprender a cantar: mide tu rango vocal, enseña lo básico, practica escalas y termina con canciones, todo en tu tono. Escuchás la nota, la cantás y ves en vivo cuán afinado estás.

Usala en https://hivancar.github.io/afina/

Son un archivo, `index.html`, y la carpeta `piano/` con los sonidos. Sin instalación ni dependencias (solo carga las tipografías de Google Fonts).

## Publicarla gratis en GitHub Pages

1. En GitHub creá un repositorio nuevo **público**, por ejemplo `afina`.
2. Tocá **Add file → Upload files**, subí `index.html`, `README.md` y la carpeta `piano` y confirmá con **Commit changes**.
3. Entrá a **Settings → Pages**. En *Source* elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guardá.
4. En unos minutos queda en `https://hivancar.github.io/afina/`.

El micrófono solo funciona con HTTPS (GitHub Pages ya lo da) o en `localhost`. Para probarla en tu computadora: `python3 -m http.server` en esta carpeta y abrí `http://localhost:8000`.

## Cómo está hecha

- **Afinación:** algoritmo YIN sobre el audio del micrófono (Web Audio API). Verde es hasta 25 centésimas de semitono de desvío.
- **Piano:** muestras de [Salamander Grand Piano V3](https://archive.org/details/SalamanderGrandPianoV3), de Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), recortadas, en mono y normalizadas. La app corrige la afinación de cada una. «La sirena» usa un sintetizador, porque un piano no puede deslizar entre notas.
- **Octavas:** en los ejercicios vale cantar la misma nota en otra octava. En el test de rango no.
- **Progreso:** se guarda en el navegador (`localStorage`). El audio no se envía a ningún lado.
- **Grabación:** opcional, en «Cantar con ritmo». Queda en la memoria de la página y se borra al volver a cantar con ritmo, cambiar de ejercicio o cerrarla.

## Agregar canciones

En `index.html`, buscá `const SONGS`. Cada nota es `semitonos:pulsos:sílaba`, con los semitonos contados desde la tónica (Do=0, Re=2, Mi=4, Fa=5, Sol=7, La=9, Si=11). El silencio es `r:pulsos`, y `_` une dos palabras en una nota. La app elige sola el tono según el rango.

Las melodías incluidas son de dominio público; las letras de «Himno a la alegría» y «Estrellita» son originales de esta app.
