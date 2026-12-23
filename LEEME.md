# Enlaces de Relataria (GitHub Pages)

Este repositorio se llama `aiacos0195-co.github.io` y publica:

- `historia/index.html`: la página a la que llevan los enlaces compartidos
  (`https://aiacos0195-co.github.io/historia/?id=…`). Con la app instalada, Android abre
  Relataria directamente; sin ella, la página manda a Google Play.
- `.well-known/assetlinks.json`: le demuestra a Android que este dominio y la app son del
  mismo dueño. Lleva dos huellas SHA-256:
  - la de la clave de firma de Google Play (la que firma lo que instalan los usuarios);
  - la de la clave de depuración, solo para probar desde Android Studio.
- `.nojekyll`: sin este archivo GitHub Pages esconde las carpetas que empiezan por punto,
  y `assetlinks.json` no se publicaría.
