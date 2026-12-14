# VERBIA

Proyecto Android de interpretación y traducción de voz.

## Compilación de la versión experimental Gemini Live

El proyecto se compila mediante GitHub Actions.

Archivos que deben estar en el repositorio:

-   `VERBIA_3_8_GEMINI_LIVE_TEST.zip` en la raíz del repositorio.
-   `Build-VERBIA-Gemini-Test.yml` dentro de `.github/workflows/`.

El workflow experimental se inicia manualmente desde la pestaña
**Actions** de GitHub mediante **Run workflow**.

## Importante

-   La versión experimental usa un identificador de paquete distinto
    para poder instalarse junto a la versión estable.
-   La clave de Gemini se configura dentro de la aplicación de prueba;
    no debe escribirse en este archivo ni compartirse en el repositorio.
-   Para probar la voz de la otra persona durante una llamada
    telefónica, activa el altavoz del teléfono.
-   Conserva una copia de la versión estable que ya funciona antes de
    sustituir cualquier instalación.

## Respaldo

Mantén los archivos ZIP de las versiones estables en un lugar seguro,
fuera del repositorio de trabajo, para poder recuperarlos si hace falta.
