# Arquitectura de BogoVIA

Cómo se arma una ruta en la aplicación publicada en [cortechcol.com/bogovia/](https://cortechcol.com/bogovia/). Este documento resume lo que explican la página [Acerca de](https://cortechcol.com/bogovia/acerca.html), la [guía](https://cortechcol.com/bogovia/guia.html) y la [privacidad](https://cortechcol.com/bogovia/privacidad.html). No describe el código de producción.

## Recorrido de una consulta

1. La persona indica el inicio y el destino. El inicio puede ser el GPS del navegador, si hay permiso, o una dirección. El destino se busca por nombre o dirección, o se toca en el mapa.
2. El navegador descarga las teselas y los datos del mapa directo de OpenFreeMap y de los servidores de teselas de OpenStreetMap. Esos servicios ven la IP y la zona que se está mirando.
3. Cuando se pide una ruta o el nombre de la ubicación, el navegador envía al servidor de BogoVIA el texto buscado o la coordenada de inicio. El servidor reenvía esa consulta a los proveedores, sin las cookies de la sesión.
4. La búsqueda de direcciones va a Nominatim (OpenStreetMap). Se dispara al pulsar Buscar.
5. El cálculo va a un motor OSRM con perfil de bicicleta, servido por FOSSGIS en su servicio público, sobre datos de OpenStreetMap. Ese perfil evita vías donde las bicicletas no tienen acceso según el mapa.
6. El servidor ordena las opciones por menor distancia. La recomendada es la más corta entre las válidas. Las alternativas se muestran con la distancia extra. Si dos variantes son casi iguales, queda una sola. La aplicación puede devolver hasta cuatro recorridos.
7. El mapa, con Leaflet y MapLibre GL JS, dibuja el trayecto. La guía por voz acompaña la navegación. Con la pantalla bloqueada o la página en segundo plano, el navegador puede pausar el GPS y la voz: la app pide mantenerla abierta y visible.
8. Si hay un vehículo guardado, su velocidad de crucero sirve para estimar el tiempo y su autonomía para avisar cuando la ruta puede superarla.

```mermaid
sequenceDiagram
  actor Persona
  participant Nav as Navegador
  participant Mapa as Teselas del mapa
  participant Srv as Servidor de BogoVIA
  participant Nom as Nominatim
  participant Osrm as OSRM FOSSGIS

  Persona->>Nav: Inicio, destino o toque en el mapa
  Nav->>Mapa: Descarga la zona visible
  Nav->>Srv: Texto de búsqueda o coordenadas
  Srv->>Nom: Consulta de dirección
  Nom-->>Srv: Punto encontrado
  Srv->>Osrm: Inicio y destino, perfil de bicicleta
  Osrm-->>Srv: Recorridos posibles
  Srv-->>Nav: Más corta y alternativas
  Nav-->>Persona: Mapa, distancia, tiempo y voz
```

## Qué se guarda

Sin cuenta, la ubicación se usa en el dispositivo para mostrarte en el mapa. No se guarda un historial de recorridos en una cuenta. Las respuestas de los servicios de OpenStreetMap pueden quedar en caché hasta 7 días, sin asociarse a una persona.

Con cuenta se guardan el usuario, un nombre visible opcional, el correo (sin verificar y sin correos de publicidad) y la contraseña solo como hash. También las patinetas y las preferencias de ruta, hasta 20 lugares con el nombre que tú les pongas, y el último viaje planificado: inicio, destino, vehículo, distancia y tiempo estimado. Ese último viaje se reemplaza en cada ruta nueva. No es un historial de movimiento y no se guarda el recorrido GPS.

Los puntos y las insignias existen solo con cuenta. Al tocar Ir se registra la navegación mientras está activa. Al terminar queda un resumen (estado, puntos y una referencia del destino) para la insignia. La llegada la reporta el GPS del navegador. Los puntos no se canjean, no valen dinero y no hay ranking público.

La cuenta se puede descargar en JSON o eliminar desde la aplicación, con los vehículos asociados.

## Límites

Para controlar el uso, sin cuenta hay 3 consultas de ruta al día y con cuenta 6. Se renuevan a las 00:00, hora de Bogotá. Una consulta es un plan nuevo de inicio y destino. Ver alternativas, repetir el mismo plan o recalcular hacia el mismo destino no descuenta. Si no se encuentra ruta, tampoco.

## Qué no afirma el mapa

Textos como el porcentaje estimado de ciclorruta o de calle calma, o la etiqueta «por avenida», salen de nombres y tipos de vía de OpenStreetMap. No hay una verificación en terreno de ciclorrutas, iluminación, pavimento ni seguridad. Las preferencias (priorizar ciclorruta, evitar vías principales, adoquín o empedrado, vías sin pavimentar, preferir calles iluminadas de noche) se piden al calcular, pero dependen de esos datos y no siempre se pueden cumplir.

La guía de la app resume normas de vehículos eléctricos livianos y remite al texto oficial. BogoVIA no clasifica el vehículo ni garantiza que una ruta sea segura o legal en todo momento. La moto eléctrica se puede guardar y no tiene cálculo de ruta.

## Créditos publicados

- Datos del mapa: colaboradores de OpenStreetMap, licencia ODbL.
- Mapa base vectorial: OpenFreeMap / OpenMapTiles.
- Rutas: OSRM con perfil de bicicleta, servido por FOSSGIS.
- Búsqueda: Nominatim de OpenStreetMap.
- Bibliotecas de mapa: Leaflet y MapLibre GL JS.
- Autoría: Nicolas Cortes Oviedo, Cortech, Colombia.
