# GitHub WebHooks
App en node para comprender el uso de webhooks, se implementa un webhook en un repositorio de GitHub y le damos un endpoint creado con node y express. En este ejemplo solo recibimos las acciones generadas por los issues y la estrella, y esa acción se imprime en consola.

Info GitHub WebHooks: [GitHub-webhooks](https://docs.github.com/en/webhooks);

## Run aplication
1. Renombrar archivo .env.template a .env, e implementar variables de entorno. 
2. Run ```pnpm install``` para instalar dependencias.
3. Run ```pnpm dev``` para correr aplicación