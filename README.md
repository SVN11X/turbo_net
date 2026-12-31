[Read this page in English](README.en.md)

# turbo_net

Una página web para saber qué tan rápida es tu conexión a internet.

**[Abrir turbo_net](https://svn11x.github.io/turbo_net/)**

![La página de turbo_net antes de una prueba, con el medidor en cero, el botón para iniciar y las casillas de resultados.](docs/images/capture-meter.es.svg)

## La idea en un minuto

Una videollamada se corta y no sabes si el problema es tu internet.

Con turbo_net lo mides:

1. **🌐 Abre** la página.
2. **▶️ Pulsa** **Iniciar test completo** y espera.
3. **📊 Lee** la velocidad y la evaluación.
4. **📋 Copia** el resultado si quieres enviarlo.

La página guarda tus últimos seis resultados en tu navegador.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Mbps | Millones de bits por segundo. Más es más rápido. |
| Ping | Cuánto tarda en responder la red. Menos es mejor. |
| Jitter | Cuánto cambia ese tiempo entre un intento y otro. |

## Inicio rápido

No hay que instalar nada: [abre la página](https://svn11x.github.io/turbo_net/) y pulsa **Iniciar test completo**. Al terminar aparece **Prueba finalizada**, con descarga, subida, ping y jitter.

La prueba gasta datos. Son cerca de 13 MB en modo ligero, 31 en el recomendado y 52 en el intensivo. Tenlo en cuenta si tu plan es limitado.

## Un paso más: qué pasa por dentro

![La prueba mide primero cuánto tarda en responder la red, después la velocidad de descarga y al final la de subida.](docs/images/how-it-works.es.svg)

La prueba mide primero la respuesta, después la descarga y al final la subida. Para ello envía y recibe datos de un servidor de Cloudflare, una empresa que ofrece servicios de internet. El resultado depende de tu red en ese momento y es aproximado.

La casilla **Pérdida HTTP** cuenta las peticiones de la primera parte que fallaron.

## Para profundizar

[Referencia](docs/reference.md): archivos del proyecto y cómo publicarlo.

## Contribuir

Propón un cambio con una solicitud en GitHub.

## Licencia

Todavía no se eligió una licencia, así que los derechos siguen siendo del autor.
