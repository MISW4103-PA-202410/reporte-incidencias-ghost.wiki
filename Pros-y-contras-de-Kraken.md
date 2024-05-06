# Pros y contras de Puppeteer


## Pros:

- Automatización de navegadores: Kraken permite automatizar acciones en un navegador web, como hacer clic en botones, llenar formularios, navegar por páginas, etc.
- Interacción con páginas dinámicas: Es capaz de manejar páginas web dinámicas que utilizan JavaScript, lo que lo hace útil para pruebas en aplicaciones web modernas.
- Capturas de pantalla y generación de PDF: Permite tomar capturas de pantalla de páginas web y generar archivos PDF, lo que es útil para realizar informes o pruebas visuales.
- Genera un reporte de los features y escenarios ejecutados, dando un mayor detalle de la automatización de pruebas ejecutadas.
- Muy fácil de usar y la syntaxis es muy fácil de entender para poder proporcionar un mayor contexto de lo que se está realizando.

## Contras:

- No es posible especificar el orden de los escenarios que se tienen que ejecutar las features, por lo tanto se tienen que repetir muchos pasos en diferentes tests.
- No es posible ejecutarlo de manera headless, por lo que consume muchos más recursos.
- La eficiencia de ejecución se basa en la lógica definida en el archivo de steps.js, por lo que se requiere realizar un muy buen scrapping para poder identificar los elementos de la manera más eficiente posible.
