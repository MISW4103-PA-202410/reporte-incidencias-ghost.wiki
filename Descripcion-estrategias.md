# Estrategia de Pool de Datos para Pruebas Automatizadas en GHOST

## Introducción

Para la realización de pruebas, tuvimos en cuenta varias librerías que pudieran proveernos los datos ficticios necesarios. Entre ellas, Faker nos ayudó a generar una serie de párrafos para las descripciones de Tags, donde se incluyen caracteres de diferentes tipos: emojis, caracteres japoneses, porciones de código HTML, y combinaciones en UTF-8 y otros formatos para validar la respuesta del navegador.

## Estrategias de Pool de Datos

### Estrategia de Pool de Datos A-Priori

La estrategia de pool de datos a-priori se basa en la utilización de un conjunto de datos predefinidos y conocidos que son representativos de los casos de uso y las validaciones requeridas. En nuestro proyecto de pruebas automatizadas para GHOST, esta estrategia se implementa utilizando los datos especificados en el archivo properties.json. Este archivo contiene datos específicos y controlados que se usan para validar funcionalidades críticas del sistema de manera consistente y predecible.

Por ejemplo, los datos en properties.json incluyen valores como el correo electrónico ("EMAIL": "jaime@example.com"), contraseñas ("PASSWORD": "EgVLGq2!L5fXLt$"), nombres completos ("FULL_NAME": "Jaime Larson"), títulos de blog ("BLOG_TITLE": "Kraken tests E2E"), y otros valores necesarios para configurar y validar diferentes funcionalidades del sistema. Estos datos predefinidos son utilizados en los escenarios de prueba para asegurar que el sistema maneje adecuadamente situaciones comunes y esperadas.

Un caso específico es la creación de un tag sin nombre. Utilizando el valor "TAG_NAME": "tag-name-test-e2e", se puede verificar que el sistema genere un mensaje de error apropiado cuando se intenta crear un tag sin especificar un nombre, validando así el manejo de entradas inválidas. Este tipo de prueba es crucial para asegurar que el sistema implemente correctamente las restricciones y validaciones requeridas para los campos obligatorios.

Además, otros valores como "ERROR_NAME_MESSAGE_TAG": "You must specify a name for the tag." y "ERROR_NAME_MESSAGE_HEX_COLOR": "The colour should be in valid hex format" se utilizan para verificar que el sistema no solo maneje adecuadamente los errores, sino que también proporcione mensajes de error claros y específicos. Estos mensajes predefinidos ayudan a asegurar que el feedback al usuario sea coherente y útil, mejorando la usabilidad del sistema.

### Estrategia de Pool de Datos (Pseudo) Aleatorio Dinámico

La estrategia de pool de datos (pseudo) aleatorio dinámico permite generar datos semi-aleatorios durante la ejecución de las pruebas, siguiendo reglas específicas para asegurar que los datos sean válidos pero variados. Esta estrategia se emplea, por ejemplo, en la generación de colores aleatorios para los tags y en la inclusión de encabezados y pies de página aleatorios pero formateados correctamente. Utilizando la librería Faker, podemos generar datos como nombres de tags, descripciones y otros valores que, aunque aleatorios, cumplen con las restricciones y formatos necesarios. Esto permite una validación más amplia y robusta del sistema frente a variaciones controladas de datos.

Para ilustrar cómo se maneja esta estrategia, consideremos el siguiente ejemplo de generación de datos pseudo-aleatorios. En el script, utilizamos Faker para crear descripciones realistas para tags, encabezados y pies de página. Aquí se genera una lista de descripciones utilizando la función `generateRealisticDescriptionsForX`, que produce textos coherentes y variados para las pruebas. Por ejemplo, cada descripción incluye nombres de compañías, direcciones, productos, frases de hackers y diferentes idiomas, incluyendo emojis y caracteres especiales. Esta diversidad asegura que el sistema sea probado con una amplia gama de entradas plausibles.

```javascript
function generateRealisticDescriptionsForX(count) {
  let descriptions = [];
  for (let i = 0; i < count; i++) {
    let description = `
      ${faker.company.name()} is known for ${faker.company.bsBuzz()}. 
      They are located at ${faker.location.streetAddress()}, ${faker.location.city()}, ${faker.location.country()}.
      The company specializes in ${faker.company.bsNoun()} and has a reputation for ${faker.company.catchPhrase()}.
      Their mission is to ${faker.company.bs()}. Customers can reach out via email at ${faker.internet.email()} or by phone at ${faker.phone.number()}.
      One of their popular products is the ${faker.commerce.productName()}, which is loved for its ${faker.commerce.productAdjective()} ${faker.commerce.productMaterial()}.
      Additionally, the company emphasizes ${faker.hacker.ingverb()} and ${faker.hacker.noun()} in their daily operations.
      Here is an interesting quote from the company: "${faker.hacker.phrase()}".
      They also provide the following service: ${faker.lorem.sentence()}.
      Check out their website: ${faker.internet.url()}
      Follow them on Twitter: @${faker.internet.userName()}
      Here's a popular tweet from them: "${faker.hacker.phrase()} #${faker.hacker.abbreviation()} ${faker.internet.url()} 😀😃😄😁😆😅😂🤣😊😇🙂🙃😉😌😍🥰😘😗😙😚😋😛😝😜🤪🤨🧐🤓😎🥳"
      这是一个测试段落。 😊😊😊 #测试
      Aquí hay una frase en español: "${faker.lorem.sentence()}". 
      Voici une phrase en français: "${faker.lorem.sentence()}". 
      Hier ist ein Satz auf Deutsch: "${faker.lorem.sentence()}". 
    `;
    descriptions.push(description);
  }
  return descriptions;
}
```

Además, para los encabezados y pies de página, utilizamos una función similar generateRealisticParagraphsForFooterAndHeader, que crea párrafos variados que incluyen información de contacto, frases comunes y fragmentos de código. Estos datos son luego almacenados en archivos JSON, que son utilizados durante las pruebas para poblar los campos relevantes en la aplicación.

```javascript
function generateRealisticParagraphsForFooterAndHeader(count) {
  let paragraphs = [];
  for (let i = 0; i < count; i++) {
    let paragraph = `
      ${faker.person.fullName()} lives at ${faker.location.streetAddress()}, ${faker.location.city()}, ${faker.location.country()}. 
      You can contact them via email at ${faker.internet.email()} or call them at ${faker.phone.number()}. 
      They often say: "${faker.hacker.phrase()}". Their favorite colors are ${faker.color.human()} and ${faker.color.human()}.
      They enjoy ${faker.company.catchPhrase()} and ${faker.lorem.sentence()}. 
      Also, they often use emojis like 😀😃😄😁😆😅😂🤣😊😇🙂🙃😉😌😍🥰😘😗😙😚😋😛😝😜🤪🤨🧐🤓😎🥳.
      Here's a snippet of HTML code:
      <script>
        console.log('${faker.hacker.phrase()}');
      </script>
      And a sample of JavaScript code:
      <script async src="https://www.googletagmanager.com/gtag/js?id=UA-${faker.string.alphanumeric(8)}"></script>
      <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'UA-${faker.string.alphanumeric(8)}');
      </script>
      这是一个测试段落。 😊😊😊
      Aquí hay una frase en español: "${faker.lorem.sentence()}". 
      Voici une phrase en français: "${faker.lorem.sentence()}". 
      Hier ist ein Satz auf Deutsch: "${faker.lorem.sentence()}". 
    `;
    paragraphs.push(paragraph);
  }
  return paragraphs;
}
```

El uso de estas funciones dentro de los tests permite generar datos realistas y variados de forma dinámica, asegurando que las pruebas no solo validen la funcionalidad esperada sino también la robustez del sistema frente a una amplia gama de entradas posibles. Esta metodología garantiza que se puedan detectar y corregir posibles fallos de validación de datos, mejorando así la calidad general del software.

### Estrategia de Escenario Aleatorio

La estrategia de escenario aleatorio se utiliza para generar datos completamente aleatorios, sin restricciones específicas, permitiendo explorar una amplia gama de posibles entradas y comportamientos del sistema. Ejemplos de esto incluyen la creación de tags con nombres, descripciones y títulos de Facebook de longitud variable y aleatoria, así como la inclusión de imágenes aleatorias en diferentes secciones de los tags. Esta estrategia es especialmente útil para descubrir comportamientos inesperados y garantizar que el sistema sea resistente a entradas fuera de lo común. Faker se usa aquí para generar estos datos de manera dinámica, asegurando la variabilidad y la cobertura exhaustiva de las pruebas.

En la implementación de las pruebas automatizadas para GHOST, hemos incorporado un script específico para la generación de texto aleatorio, utilizando la biblioteca Faker. Este script, generateRandomText, es una pieza fundamental en nuestra estrategia de escenario aleatorio. El script permite la creación de textos con longitudes variables dentro de un rango especificado, asegurando que el sistema sea probado con una amplia variedad de entradas. El generador crea textos combinando palabras en inglés, caracteres alfanuméricos, caracteres japoneses y emojis, lo que resulta en datos altamente diversos y poco predecibles. Esta aleatoriedad se consigue mediante la selección dinámica de diferentes tipos de caracteres y estructuras de texto, lo que añade una capa extra de complejidad y variabilidad a nuestras pruebas. Al utilizar este enfoque, podemos evaluar cómo el sistema maneja entradas de texto que pueden contener cualquier combinación de estos caracteres, asegurando que nuestras pruebas no solo validan la funcionalidad básica sino también la robustez del sistema frente a entradas no convencionales.

```javascript
function generateRandomText(minLength, maxLength) {
  const length = faker.datatype.number({ min: minLength, max: maxLength });
  const characters =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()_+[]{}|;:,.<>?";
  const japaneseCharacters = "あいうえおかきくけこさしすせそたちつてと";
  const emojis = "😀😃😄😁😆😅😂🤣😊😇🙂🙃😉😌😍🥰😘😗😙😚😋😛😝😜🤪🤨🧐🤓😎🥳";
  const mixedCharacters = characters + japaneseCharacters + emojis;

  let title = "";
  while (title.length < length) {
    const randomType = faker.datatype.number({ min: 0, max: 3 });
    switch (randomType) {
      case 0:
        title += faker.lorem.word();
        break;
      case 1:
        title += mixedCharacters.charAt(
          faker.datatype.number({ min: 0, max: mixedCharacters.length - 1 })
        );
        break;
      case 2:
        title += faker.string.alphanumeric(
          faker.datatype.number({ min: 1, max: 10 })
        );
        break;
      case 3:
        title += faker.lorem.sentence();
        break;
    }
    if (title.length < length) {
      title += " ";
    }
  }
  return title.substring(0, length).trim();
}
```