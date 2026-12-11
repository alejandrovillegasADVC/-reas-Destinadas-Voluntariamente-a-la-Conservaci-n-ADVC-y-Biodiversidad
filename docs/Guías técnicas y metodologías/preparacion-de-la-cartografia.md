# Guía para preparar la cartografía de una ADVC

Esta guía explica cómo preparar el mapa y el cuadro de construcción que pide la CONANP para certificar una Área Destinada Voluntariamente a la Conservación (ADVC). Está pensada para quien arma el expediente, ya sea el propietario o el técnico. Lo importante del mapa, es que tiene que decir, sin lugar a dudas, **dónde está el predio, cuánto mide y con qué colinda**, y esa información tiene que ser **la misma** en el mapa, en la solicitud, en el acta de asamblea y en la Estrategia de Manejo.

## 1. Qué pide la CONANP

| **Documento** | **Qué debe decir sobre cartografía** |
| --- | --- |
| Reglamento de la LGEEPA en materia de ANP, art. 127, fracción IV | La solicitud se acompaña de un mapa georreferenciado del área, expresado en coordenadas UTM, con el datum oficial vigente, y de fotografías del predio. |
| Formato FF-CNANP-005, numeral 17.7 | El Mapa georreferenciado de la ubicación del área, el cual podrá incluir la zonificación y subzonificación de la misma, expresado en un sistema de coordenadas UTM, con Datum oficial vigente de acuerdo con el Sistema Geodésico Nacional del Instituto Nacional de Estadística y Geografía, e integrar el(los) cuadro(s) de construcción en proporciones legibles. La superficie de los polígonos resultantes del cuadro(s) de construcción, deberá coincidir con la superficie señalada en el numeral 14 del formato. |
| Formato FF-CNANP-005, instructivo punto 14 | La superficie a certificar debe ser consistente en todos los apartados en los que se mencione: formato de solicitud, anexos, Estrategia de Manejo y cartografía. En ejidos y comunidades, además, debe ser acorde con la manifestada en el acta de asamblea (numeral 17.4). |
| Formato FF-CNANP-005, instructivo punto 17.7 | La superficie de los polígonos resultantes del cuadro(s) de construcción deberá coincidir con la superficie señalada en el numeral 14 del formato. |
| Formato FF-CNANP-005, instructivo punto 15 | Precisar las colindancias del predio por polígono a certificar, tomadas de la escritura pública o de la documentación agraria. Si es más de un polígono, agregar las colindancias de cada uno. |
| Formato FF-CNANP-005, numeral 17.9 | La Estrategia de Manejo debe contener la zonificación, precisando la superficie de cada zona y, en su caso, subzona, considerando la superficie total del área. |
| CONANP, *Recomendaciones para completar tu formato de solicitud* (2024), págs. 3, 6 y 7 | La superficie propuesta en ningún caso debe exceder la superficie de la cual se acredite la propiedad. En ejidos y comunidades, el área a certificar deberá contemplar preferentemente las Tierras de Uso Común. Los anexos se presentan en copias simples, legibles e íntegras. Si se propone zonificación, hay que incluir el cuadro de construcción de cada zona y subzona, en proporciones legibles, y su mapa respectivo, en UTM y con datum oficial vigente. Para generar esta información, la CONANP recomienda usar un Sistema de Información Geográfica (SIG), por ejemplo, QGIS (gratuito) o Google Earth, apoyándose en los datos abiertos del RAN. |

**Importante.** Las Recomendaciones 2024 dicen que en el acta de asamblea no se especifique la superficie a certificar, solo que se certificarán Tierras de Uso Común. El instructivo vigente del formato (DOF 22 de julio de 2026, punto 14) dice lo contrario, “la superficie a certificar debe ser acorde con la manifestada en el acta de asamblea.”

El trámite es presencial y se recomienda entregar el mapa impreso en dos tantos (uno para el expediente y otro para acuse de recibo). Pregunta en la oficina de la CONANP si además aceptan el archivo digital (shapefile o KML) para agilizar la validación técnica; la norma exige únicamente el mapa impreso legible

## 2. El sistema de referencia: datum y zona UTM

Todo mapa y todo cuadro de construcción deben declarar, por escrito y en el propio mapa, estos tres datos. Sin ellos, las coordenadas no significan nada ya que dos planos con los mismos números y distinto datum describen lugares distintos.

- Datum oficial vigente: ITRF2008, época 2010.0, elipsoide GRS80. Es el marco oficial de México, establecido por la Norma Técnica del Sistema Geodésico Nacional (DOF 23 de diciembre de 2010) y adoptado por el INEGI. El plano debe decir "ITRF2008" en sus especificaciones técnicas.

- Proyección: UTM (Universal Transversa de Mercator), zona que corresponda al predio. México queda entre las zonas UTM 11 y 16. La zona se define por la longitud:

- Zona 13N: Jalisco, Nayarit, Colima, Michoacán (oeste).

- Zona 14N: centro del país y la mayor parte de Oaxaca (al oeste del meridiano 96° O).

- Zona 15N: sureste, incluido el Istmo de Tehuantepec (al este del meridiano 96° O) y Chiapas.

- Zona 16N: oriente de la península de Yucatán.

- Código EPSG (el código que usan los programas de SIG para ese sistema): México ITRF2008 / UTM zona 11N es EPSG:6366; 12N, EPSG:6367; 13N, EPSG:6368; 14N, EPSG:6369; 15N, EPSG:6370; 16N, EPSG:6371.

Tres advertencias:

1. WGS84 no es el datum oficial de México. Es el sistema de los aparatos GPS y de los mapas de internet, y en la práctica casi coincide con el ITRF2008 (las diferencias son del orden de un metro), pero el plano que se entrega a la CONANP debe declarar ITRF2008. Un estudio técnico de 2019, por ejemplo, presentó su cuadro de construcción en "WGS84 proyectado en UTM Zona 13"; hoy ese plano habría que actualizarlo al datum vigente antes de presentarlo.

2. El GPS entrega las coordenadas en la época actual, no en la época 2010.0. El topógrafo o el técnico tiene que transformarlas a la época oficial antes de entregar el plano. Cuando contrates el levantamiento, pide por escrito: "en ITRF2008, época 2010.0, coordenadas UTM, zona [la que corresponda]".

3. Nunca mezcles sistemas en un mismo expediente. No entregues el mapa en UTM y el cuadro en grados decimales, ni un polígono en una zona UTM y otro en otra. Todo el expediente usa un solo datum y una sola zona (si el predio cae justo en el límite entre dos zonas, elige la zona donde cae la mayor parte del polígono y anótalo).

## 3. El polígono: los puntos del predio

El polígono es la figura cerrada que forman los vértices del predio. Es el corazón de la cartografía, todo lo demás (superficie, colindancias, zonificación) se calcula o se verifica a partir de él.

1. Levanta los vértices en campo, en orden. Se recorren en sentido horario o antihorario, sin saltos, y se numeran 1, 2, 3… en ese orden. El orden importa, es lo que define la figura.

2. El polígono se cierra. El último renglón del cuadro de construcción repite el vértice 1 con sus mismas coordenadas. Un polígono sin cerrar no tiene superficie calculable.

3. Sin auto-intersecciones. Los lados del polígono no deben cruzarse entre sí. Si al dibujarlo las líneas se cruzan, hay un vértice fuera de orden o mal levantado: se corrige en campo, no en el escritorio.

4. Un polígono por área; si son varios, uno por cada uno. Se puede certificar un predio formado por más de un polígono, pero cada polígono lleva su propio cuadro de construcción, sus propias colindancias y su propia superficie, y la suma de todos debe ser la superficie del numeral 14.

5. El polígono debe caber dentro de la propiedad. Antes de entregar, compáralo con el documento que acredita la propiedad: escrituras públicas (propiedad privada) o plano oficial del Registro Agrario Nacional (ejidos y comunidades). Si el polígono se sale del predio, o deja fuera parte de lo que se quiere certificar, el levantamiento está mal.

6. Coordenadas con decimales suficientes. En UTM, las coordenadas se expresan en metros; anota al menos dos decimales (o metros enteros si el levantamiento es con GPS de mano y así lo documenta el técnico). No redondees a cientos de metros: un redondeo así mueve el polígono decenas de metros y cambia la superficie.

## 4. El cuadro de construcción

El cuadro de construcción es la tabla con las coordenadas de cada vértice. Es lo que la CONANP usa para reconstruir el polígono y verificar la superficie. Va dentro del mapa o como anexo del mapa, en proporciones legibles, letra que se pueda leer impresa, sin reducirlo a un tamaño en el que los números se vuelvan manchas.

### Ejemplo

| **Vértice** | **X (m)** | **Y (m)** |
| --- | --- | --- |
| 1 | 504421.00 | 2251146.00 |
| 2 | 505043.00 | 2252799.00 |
| 3 | 505316.00 | 2253523.00 |
| … | … | … |
| 45 | 504421.00 | 2251146.00 |

El encabezado del cuadro debe decir: "Coordenadas en ITRF2008, época 2010.0, proyectadas en UTM Zona [13N / la que corresponda]". El último renglón repite el vértice 1: así se cierra el polígono.

El ejemplo de arriba es real corresponde al ADVC "La Crucecita y Los Tepames", del Ejido Toledo Yerbabuena y Anexos, en Talpa de Allende, Jalisco. Su cuadro de construcción tiene 45 vértices y cierra en el vértice 1; la superficie que resulta es de 516.59 hectáreas, la misma que aparece en el resto de su estudio técnico. Nótese que ese estudio es de 2019 y declaró datum WGS84; hoy habría que presentarlo en ITRF2008 (ver sección 2).

Algunas precisiones:

- Columnas mínimas: vértice, X, Y. Si el técnico además anota el rumbo y la distancia entre vértices, mejor, pero no es obligatorio: con X y Y basta para reconstruir el polígono.

- Un cuadro por polígono y uno por cada zona y subzona. Si el área tiene dos polígonos, son dos cuadros. Y si la Estrategia de Manejo propone zonificación, las Recomendaciones 2024 piden incluir el cuadro de construcción de cada zona y subzona, en proporciones legibles, con su mapa respectivo. Cada cuadro con su propio encabezado y propia superficie, y la suma de las zonas debe ser la superficie total del área.

- La superficie se calcula del polígono, no se inventa. El topógrafo o el programa de SIG la calcula a partir de los vértices cerrados (fórmula de Gauss). Quien arma el expediente verifica que ese número sea exactamente el mismo que aparece en el numeral 14 del formato, en el acta de asamblea y en la Estrategia de Manejo, y que nunca exceda la superficie acreditada en la escritura pública o en el plano oficial del RAN (debiendo coincidir con ella si se certifica el predio completo). Si algún dato no cuadra, hay que corregirlo antes de entregar, no después.

## 5. Las colindancias

El formato pide precisar las colindancias del predio por polígono (instructivo, punto 15). Se toman de la escritura pública o de la documentación agraria, no de memoria ni de lo que "se sabe" en la comunidad.

- Se pueden citar por puntos cardinales (norte, este, sur y oeste) o por rumbos laterales (noreste, sureste, suroeste y noroeste), según como vengan en el documento que acredita la propiedad.

- Se debe especificar si el predio limita con terrenos del mismo ejido o comunidad, o con propiedad privada.

- Si es más de un polígono, las colindancias de cada uno se precisan en el apartado de observaciones del formato o en un documento anexo.

- Las colindancias del formato y las del mapa deben decir lo mismo. Si el mapa muestra un vecino distinto al que dice la escritura, hay que aclararlo antes de entregar.

## 6. El mapa, ¿qué debe mostrar?

El formato pide un mapa georreferenciado de la ubicación del área, que incluya la zonificación y subzonificación (numeral 17.7). En la práctica, conviene entregar dos mapas o un mapa con ambos contenidos:

1. Mapa de localización: muestra dónde está el predio (estado, municipio, localidad o ejido más cercano y vías de acceso) con el polígono dibujado sobre una base legible, como la cartografía topográfica o imagen satelital con referencia del INEGI.

2. Mapa de zonificación: muestra el mismo polígono dividido en las zonas y subzonas definidas en la Estrategia de Manejo (por ejemplo, zonas núcleo y de amortiguamiento, con sus respectivas subzonas), indicando la superficie de cada una. La suma de todas las zonas debe ser exactamente igual a la superficie total del área.

3. Todo mapa debe llevar:

- Flecha de norte y escala gráfica (barra de escala), además de la escala numérica (por ejemplo, 1:10,000).

- Leyenda que explique cada color, símbolo y línea.

- Sistema de referencia escrito en el mapa, datum ITRF2008 época 2010.0, zona UTM y código EPSG.

- Datos de identificación: nombre del ADVC o del predio, municipio y estado, fecha de elaboración y quién lo elaboró.

- Cuadro de construcción integrado o anexo, legible.

- Fuente de la base cartográfica (por ejemplo, INEGI) y fecha de esa base.

Sobre la escala: no hay una escala única obligatoria; se elige la que permita leer el polígono, los vértices y las etiquetas. Para la mayoría de los predios, escalas entre 1:10,000 y 1:50,000 funcionan; un predio muy grande puede necesitar una escala menor y un predio chico, una mayor. Lo que no se acepta es un mapa en el que el polígono es una manchita sin etiquetas o en el que el cuadro de construcción no se lee.

## 7. Los traslapes, ¿cómo verificar que el polígono no se traslapa con otro?

Un traslape es que el polígono que se quiere certificar se encime, total o parcialmente, con el polígono de otra ADVC ya certificada, de un área natural protegida federal o de un predio vecino. Es uno de los problemas más comunes y de los más caros, la CONANP valida el polígono contra sus registros, y un traslape no resuelto detiene el trámite.

Antes de entregar, verifica el polígono contra estas fuentes.

1. El plano oficial del Registro Agrario Nacional (ejidos y comunidades) o las escrituras (propiedad privada): el polígono a certificar no debe salirse del predio que acreditan esos documentos.

2. El listado oficial de ADVC de la CONANP y el SIMEC: revisa si hay otra ADVC certificada en la misma zona y compara su ubicación con tu polígono. El listado oficial está en el portal de la CONANP.

3. El geoportal de la CONABIO: publica la capa de ADVC en formato shapefile, que se puede abrir en un programa de SIG y cruzar con tu polígono para ver si hay encimamientos. Ojo: esa capa es de agosto de 2022, así que sirve como primer filtro; la verificación definitiva es contra el listado oficial de la CONANP y el SIMEC, que están actualizados.

4. Los polígonos de las áreas naturales protegidas federales cercanas: si el predio colinda con un parque nacional o una reserva, verifica que tu polígono no se meta dentro de esa ANP, salvo que así esté planeado y documentado.

5. Los predios vecinos: si el levantamiento se hizo con los colindantes presentes o con sus documentos a la vista, es mucho menos probable que el polígono se coma terreno ajeno.

Qué hacer si encuentras un traslape.

- No lo escondas ni lo "ajustes" moviendo vértices en el escritorio. Revisa el levantamiento en campo y los documentos de propiedad.

- Si el traslape es con otra ADVC o con un ANP federal, acude a la oficina de la CONANP antes de ingresar la solicitud: ahí te dirán si el polígono debe corregirse o si hay un registro que actualizar.

- Si el traslape es con un predio vecino, se resuelve con los documentos de ambos predios y, si hace falta, con un nuevo levantamiento conjunto.

## 8. Errores frecuentes

Estos son los errores que más se ven en los expedientes, y los que más retrasan la certificación:

1. Coordenadas sin datum ni zona. Un cuadro que solo dice "X, Y" sin decir en qué sistema están no se puede validar. Siempre: ITRF2008, época 2010.0, UTM, zona y código EPSG.

2. Mezclar sistemas. Parte del expediente en UTM y parte en grados decimales, o un polígono en zona 14N y otro en 15N. Un solo sistema en todo el expediente.

3. Polígono sin cerrar. Falta el último renglón que repite el vértice 1, o el primer y el último vértice no coinciden. Sin cierre no hay superficie.

4. Vértices fuera de orden o con líneas que se cruzan. El polígono dibujado se ve como un nudo. Se corrige en campo.

5. Traslape con otra ADVC, con un ANP o con el predio vecino. Ver sección 7.

6. Superficie que no coincide. La del cuadro de construcción no es la del numeral 14, o no es la del acta, o no es la de la Estrategia de Manejo. El instructivo exige que sea la misma en todos lados (puntos 14 y 17.7). Tampoco puede exceder la superficie de la que se acredite la propiedad, si las escrituras dicen 100 hectáreas, no se pueden certificar 120.

7. Zonificación incoherente con la Estrategia de Manejo. Si la Estrategia propone zonificación, el mapa debe incluir esas mismas zonas y subzonas con su superficie exacta.

8. Formato no legible. El mapa es una foto de pantalla, el cuadro de construcción está reducido a letra ilegible, o el mapa no trae escala, norte ni leyenda. Lo que no se puede leer no se puede validar.

9. Polígono que no corresponde a la propiedad. El mapa dibuja un área que no es la que acreditan las escrituras o el plano oficial del RAN.

10. Colindancias inventadas o copiadas de otro documento. Las colindancias se toman de la escritura o de la documentación agraria (punto 15).

Si la CONANP encuentra alguno de estos problemas, emite una prevención: el solicitante tiene un plazo para corregir (Reglamento, art. 128). Corregir antes de entregar es más rápido que corregir con el trámite ya corriendo.

## Anexo A. Modelo de cuadro de construcción (para copiar)

Coordenadas en ITRF2008, época 2010.0, proyectadas en UTM Zona [___] (EPSG: [___]). Superficie resultante: [___] hectáreas.

| **Vértice** | **X (m)** | **Y (m)** |
| --- | --- | --- |
| 1 | [___] | [___] |
| 2 | [___] | [___] |
| 3 | [___] | [___] |
| 4 | [___] | [___] |
| 5 | [___] | [___] |
| … | … | … |
| 1 | [___] | [___] |

El último renglón repite el vértice 1 con sus mismas coordenadas: así se cierra el polígono.

## Anexo B. Ficha de datos del mapa (para llenar)

- Nombre del ADVC o del predio: [___]

- Municipio y estado: [___]

- Datum: ITRF2008, época 2010.0, elipsoide GRS80

- Proyección y zona UTM: [___] (código EPSG: [___])

- Escala del mapa: [___]

- Base cartográfica y fecha: [___]

- Fecha de elaboración del mapa: [___]

- Elaboró (nombre y, en su caso, cédula o registro): [___]

- Superficie del polígono (del cuadro de construcción): [___] hectáreas

- Superficie en el numeral 14 del formato: [___] hectáreas

- Superficie en el acta de asamblea: [___] hectáreas

- Superficie en la Estrategia de Manejo: [___] hectáreas

- Número de polígonos: [___]

- Verificación de traslapes realizada el: [___], contra: [___]

## Para seguir

- [Documentos del trámite](../Formatos,%20plantillas%20y%20herramientas/documentos-del-tramite.html)

- [La Estrategia de Manejo](estrategia-de-manejo.html)

- [Los cinco pasos para certificarse](los-cinco-pasos.html)

- [Consentimiento libre, previo e informado para certificar una ADVC](../Gobernanza%20y%20gesti%C3%B3n%20comunitaria/consentimiento-libre-previo-e-informado.html)

## Fuentes

- Formato de solicitud FF-CNANP-005 (homoclave CNANP-00-005-B), instructivo, puntos 14, 15, 17.7 y 17.9. Acuerdo de simplificación de la SEMARNAT, DOF 22 de julio de 2026. Copia del formato en este repositorio: [CNANP-00-005-B.pdf](https://raw.githubusercontent.com/alejandrovillegasADVC/Areas-Destinadas-Voluntariamente-a-la-Conservacion-ADVC/main/Formatos,%20plantillas%20y%20herramientas/CNANP-00-005-B.pdf).

- Reglamento de la LGEEPA en materia de Áreas Naturales Protegidas, arts. 127 (fracción IV) y 128.

- Norma Técnica del Sistema Geodésico Nacional (INEGI), DOF 23 de diciembre de 2010: marco oficial ITRF2008, época 2010.0, elipsoide GRS80.

- CONANP, Recomendaciones para completar tu formato de solicitud (2024). [https://advc.conanp.gob.mx/wp-content/uploads/2024/04/Recomendaciones-para-completar-tu-formato-de-solicitud_2024.pdf](https://advc.conanp.gob.mx/wp-content/uploads/2024/04/Recomendaciones-para-completar-tu-formato-de-solicitud_2024.pdf)

- QGIS, Sistema de Información Geográfica libre (recomendado por la CONANP para generar la cartografía). [https://www.qgis.org/es/site/](https://www.qgis.org/es/site/)

- Google Earth. [https://earth.google.es/](https://earth.google.es/)

- Registro Agrario Nacional, Padrón e Historial de Núcleos Agrarios (PHINA) y datos geográficos perimetrales por estado. [https://phina.ran.gob.mx/](https://phina.ran.gob.mx/)

- CONSAEFA S.C., Áreas Destinadas Voluntariamente a la Conservación del Ejido Toledo Yerbabuena y Anexos denominada "La Crucecita y Los Tepames", Talpa de Allende, Jalisco, agosto de 2019 (cuadro de construcción, cuadro 4; mapa de localización, figura 2; mapa de zonificación, figura 5). [https://transparencia.info.jalisco.gob.mx/sites/default/files/S2019084065_ADVC_INFORME.pdf](https://transparencia.info.jalisco.gob.mx/sites/default/files/S2019084065_ADVC_INFORME.pdf)

- CONABIO, geoportal: capa de Áreas Destinadas Voluntariamente a la Conservación (shapefile). [http://geoportal.conabio.gob.mx/metadatos/doc/html/advcsgost22gw.html](http://geoportal.conabio.gob.mx/metadatos/doc/html/advcsgost22gw.html)

- Portal de ADVC de la CONANP: [https://advc.conanp.gob.mx/](https://advc.conanp.gob.mx/)
