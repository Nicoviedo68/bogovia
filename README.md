<p align="center">
  <img src="assets/banner.svg" alt="BogoVIA. Rutas en bici y patineta por Bogotá." width="100%">
</p>

<p align="center">
  <a href="https://cortechcol.com/bogovia/"><img alt="Demo en vivo" src="https://img.shields.io/badge/Demo-en%20vivo-a78bfa?style=for-the-badge&amp;labelColor=040814"></a>
  <img alt="En producción" src="https://img.shields.io/badge/Estado-En%20producci%C3%B3n-22d3ee?style=for-the-badge&amp;labelColor=040814">
  <img alt="OpenStreetMap" src="https://img.shields.io/badge/OpenStreetMap-datos%20del%20mapa-7EBC6F?style=for-the-badge&amp;labelColor=040814">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-mapa-199900?style=for-the-badge&amp;labelColor=040814">
  <img alt="MapLibre GL" src="https://img.shields.io/badge/MapLibre%20GL-mapa-396CB2?style=for-the-badge&amp;labelColor=040814">
  <img alt="OSRM" src="https://img.shields.io/badge/OSRM-perfil%20bicicleta-0F172A?style=for-the-badge&amp;labelColor=040814">
  <img alt="Nominatim" src="https://img.shields.io/badge/Nominatim-b%C3%BAsqueda-7EBC6F?style=for-the-badge&amp;labelColor=040814">
</p>

<p align="center">
  Aplicación web para planear recorridos en bicicleta y patineta eléctrica por Bogotá.
  <br>
  <a href="https://cortechcol.com/bogovia/"><strong>Abrir la demo en vivo</strong></a>
  ·
  <a href="docs/arquitectura.md">Arquitectura</a>
  ·
  <a href="https://github.com/Nicoviedo68">Más proyectos de Nicolás Cortes Oviedo</a>
</p>

<p align="center">
  <a href="https://cortechcol.com/bogovia/">
    <img src="assets/demo.gif" alt="Recorrido de BogoVIA sobre el mapa de Bogotá, en la demo en vivo." width="480">
  </a>
</p>

## Qué es

BogoVIA es un planificador de rutas para moverse por Bogotá en bicicleta, bici eléctrica, patineta eléctrica y patineta manual o longboard. Escribes un inicio y un destino, o usas tu ubicación, y la aplicación muestra el recorrido sobre el mapa.

La ficha del portafolio lo presenta como caso de producción, dentro de la línea de movilidad urbana de [Cortech](https://cortechcol.com/). La aplicación publicada se describe así: rutas en bici y patineta por Bogotá, con datos de OpenStreetMap, navegación por voz y ubicación en vivo en el navegador.

El recorrido usa el motor de rutas en bicicleta de OpenStreetMap. Puedes guardar una moto eléctrica en la cuenta, pero BogoVIA no calcula rutas para ella.

## Problema que resuelve

Quien sale en bici o en patineta por Bogotá necesita ubicar el destino, ver por dónde pasar y estimar distancia y tiempo antes de arrancar. BogoVIA reúne esa planeación en el navegador.

La ruta sale de un perfil de bicicleta sobre OpenStreetMap: el motor evita, según los datos del mapa, las vías donde las bicicletas no tienen acceso. Entre las opciones válidas recomienda la más corta y muestra alternativas. Si guardas el vehículo, estima el tiempo con su velocidad de crucero y avisa cuando el recorrido puede superar la autonomía.

Las rutas son orientativas. La propia aplicación aclara que no miden seguridad, iluminación, tráfico ni el estado de la vía en vivo, y que obras, cierres o desvíos pueden no aparecer.

## Funcionalidades clave

- Buscar el destino por nombre o dirección, o marcarlo tocando el mapa. El inicio puede ser el GPS del navegador, si das permiso, o una dirección.
- Ver hasta cuatro recorridos. La recomendada es la más corta entre las válidas. Las alternativas quedan debajo, con la distancia de más. Si dos variantes son casi iguales, se muestra una sola.
- Seguir la ruta en el mapa con guía por voz. En el portafolio de Cortech esta navegación incluye la vista 3D, junto con las insignias y los retos.
- Elegir el vehículo activo: bicicleta, bici eléctrica, patineta eléctrica o patineta manual / longboard. Con cuenta puedes guardar velocidad de crucero, autonomía y preferencias de ruta.
- Pedir, al calcular, que se priorice la ciclorruta, que se eviten vías principales, adoquín o empedrado y vías sin pavimentar, o que de noche se prefieran calles iluminadas. Esas preferencias dependen de los datos del mapa y no siempre se pueden cumplir.
- Guardar hasta 20 lugares, el último viaje planificado y, al navegar con cuenta, puntos e insignias. La llegada la reporta el GPS del navegador. Los puntos no se canjean ni hay un ranking público.
- Consultar la guía de la app sobre normas de vehículos eléctricos livianos. El texto remite a la ley y no reemplaza la norma oficial.
- Cambiar entre tema claro y oscuro, y abrir la aplicación desde el navegador.

Sin cuenta hay 3 consultas de ruta al día. Con cuenta, 6. Se renuevan a las 00:00, hora de Bogotá. Ver una ruta ya calculada, sus alternativas o navegarla no descuenta una consulta nueva.

## Cómo funciona

El navegador dibuja el mapa y, si lo autorizas, lee el GPS y reproduce la guía por voz. El servidor de BogoVIA pide la búsqueda y la ruta a servicios públicos de OpenStreetMap, ordena los recorridos y guarda lo de la cuenta.

```mermaid
flowchart LR
  subgraph navegador["Navegador"]
    direction TB
    persona["Persona"] --> nav["Mapa, GPS y voz"]
    nav --> teselas["Teselas OpenFreeMap y OpenStreetMap"]
  end
  subgraph servidor["Servidor de BogoVIA"]
    direction TB
    api["Cálculo de la ruta"] --> nominatim["Nominatim"]
    api --> osrm["OSRM, perfil de bicicleta, FOSSGIS"]
    api --> cuenta["Cuenta, lugares e insignias"]
  end
  nav --> api
```

El detalle del recorrido, de lo que se guarda y de lo que el mapa no verifica está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

| Capa | Qué usa la demo |
| --- | --- |
| Navegador | Aplicación web, Leaflet, MapLibre GL JS, GPS y guía por voz del navegador |
| Mapa | OpenStreetMap (ODbL) y mapa base de OpenFreeMap / OpenMapTiles |
| Búsqueda | Nominatim, al pulsar Buscar |
| Rutas | OSRM con perfil de bicicleta, servido por FOSSGIS sobre datos de OpenStreetMap |
| Cuenta | Servidor de la aplicación, HTTPS y contraseña guardada solo como hash |

La página [Acerca de BogoVIA](https://cortechcol.com/bogovia/acerca.html) publica estos créditos. Las etiquetas de ciclorruta, calle calma o avenida son estimaciones a partir de nombres y tipos de vía de OpenStreetMap. No están verificadas en terreno.

## Demo en vivo

La aplicación en producción está en **[https://cortechcol.com/bogovia/](https://cortechcol.com/bogovia/)**.

Desde ahí también se abren la [guía](https://cortechcol.com/bogovia/guia.html), la página [acerca de](https://cortechcol.com/bogovia/acerca.html) y la [privacidad](https://cortechcol.com/bogovia/privacidad.html). En el portafolio hay un video de 1:20 con rutas, mapa y guía por voz: [cortechcol.com](https://cortechcol.com/).

## Capturas

<p align="center">
  <a href="https://cortechcol.com/bogovia/">
    <img src="assets/demo.gif" alt="Mapa de BogoVIA con un recorrido dibujado sobre calles de Bogotá." width="480">
  </a>
</p>

<p align="center">
  <sub>Recorrido en el mapa de <a href="https://cortechcol.com/bogovia/">cortechcol.com/bogovia/</a>.</sub>
</p>

## Autor

**Nicolás Cortes Oviedo** · [Cortech](https://cortechcol.com) · [LinkedIn](https://www.linkedin.com/in/nicolas-cortes-oviedo) · [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)

BogoVIA es un proyecto de Cortech, desarrollado en Colombia. Más trabajo en el perfil de GitHub: **[github.com/Nicoviedo68](https://github.com/Nicoviedo68)**.

## Código fuente

**Código fuente privado · Showcase**

Este repositorio presenta el producto y enlaza la demo. El código de producción no se publica aquí. La nota completa está en [NOTICE.md](NOTICE.md).
