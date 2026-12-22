# NebenkostenLuchs — Revisar la liquidación de gastos

**Revisa tu liquidación de gastos alemana en minutos, con carta de reclamación incluida.**

[English](../README.md) | [中文](README_zh.md) | [Deutsch](README_de.md) | Español | [日本語](README_ja.md) | [Français](README_fr.md)

NebenkostenLuchs es una extensión de Chrome / Edge (Manifest V3) que revisa tu liquidación de gastos de vivienda alemana (Nebenkostenabrechnung) directamente en el navegador: 31 comprobaciones con referencia legal, partes de coste recalculadas en directo, el plazo de reclamación contado desde el día en que llega la liquidación, comparación con la media del DMB y con el año anterior, y una carta de reclamación editable en PDF. Las viviendas, liquidaciones, cartas e informes permanecen en tu dispositivo. Sin cuenta, sin subidas, sin telemetría.

## Qué hace

- **Revisión en tres pasos**: cabecera de la liquidación, líneas de gastos, calefacción y CO₂. Tu parte y el resultado se recalculan en directo; la importación de PDF (Pro) puede rellenar los datos de cabecera y las líneas de gastos a partir de una liquidación en PDF de texto.
- **Cabecera**: vivienda, periodo de liquidación, día en que recibiste la liquidación, superficie de la vivienda y del edificio, pagos anticipados abonados (o pago mensual), liquidación a pagar o a devolver, coste total indicado, fecha de la liquidación y una nota.
- **Líneas de gastos**: una fila por cada línea de la liquidación: tipo de gasto del catálogo BetrKV (o detectado por el texto), denominación original, coste total, clave de reparto (superficie, consumo, personas, unidades, otra, no indicada), tu parte y si el gasto está pactado en tu contrato.
- **Calefacción y agua caliente**: líneas separadas o combinadas, porcentaje por consumo indicado en la liquidación, si se facturó por consumo, si llegó la información mensual de consumo y si los contadores son de lectura remota.
- **CO₂**: energía de calefacción, emisiones del edificio (kg CO₂/m²/año), coste total de CO₂ y la parte del propietario indicada en la liquidación.

## Las 31 comprobaciones

Cada resultado indica la regla y la referencia legal, explica qué significa y qué puedes hacer.

- **Formales y aritméticas (F01–F09)**: periodo de más o menos de 12 meses, liquidación recibida después del plazo de 12 meses del § 556 Abs. 3 BGB, pagos anticipados que no coinciden con el importe mensual, suma de líneas que no cuadra con el total indicado, parte por superficie mal calculada, resultado que no se deduce de sus propias cifras, datos que faltan, fecha de recepción ausente o solo aproximada.
- **Tipos de gasto (K01–K07)**: gastos no repercutibles como administración, mantenimiento, comisiones bancarias y alquileres impagados (§ 1 Abs. 2 BetrKV), «otros gastos de explotación» no cubiertos por tu contrato (§ 2 Nr. 17 BetrKV), tipos de gasto no reconocidos, cuota de cable/banda ancha por días posteriores al 30 de junio de 2024 (§ 2 Nr. 15 BetrKV), línea del conserje con trabajos de reparación, el mismo concepto dos veces, ninguna línea de calefacción.
- **Reparto (V01–V04)**: gastos medibles repartidos solo por superficie (§ 556a Abs. 1 BGB), superficie del edificio cambiada más de un 10 % respecto al año anterior, superficie de la vivienda distinta de la del contrato, clave de reparto cambiada respecto al año anterior.
- **Calefacción (H01–H04)**: porcentaje por consumo fuera del 50–70 % del § 7 Abs. 1 HeizkostenV, calefacción no facturada por consumo (reducción del 15 % del § 12 Abs. 1 HeizkostenV), sin información mensual de consumo (reducción del 3 %), contadores sin lectura remota (reducción del 3 % para periodos que llegan a 2027).
- **CO₂ (C01–C03)**: reparto de CO₂ de tu edificio según la CO2KostAufG, parte del propietario demasiado baja o reparto no comprobable porque falta el valor de emisiones.
- **Media y año anterior (B01–B04, Pro)**: un tipo de gasto o el total por encima de la media nacional del Betriebskostenspiegel del DMB, cambios de coste frente al año anterior o falta la liquidación del año pasado para comparar.

## Resultados e importes

- **Importes fijos**: cobros excesivos o ya no exigibles (por ejemplo un gasto no repercutible, la cuota de cable posterior al 30 de junio de 2024, una parte por superficie mal calculada o una parte de CO₂ del propietario demasiado baja).
- **Posibles reducciones (estimación)**: reducciones porcentuales de la HeizkostenV, marcadas como estimación y no como promesa.
- **Notas**: explican el reparto de CO₂ y otros antecedentes sin reclamar dinero.
- Cada resultado dice **qué significa** y **qué puedes hacer**. Los resultados marcados como incidencia y con importe vienen seleccionados para la carta; los demás resultados utilizables se pueden marcar uno a uno y las notas internas quedan fuera de la carta.
- **Cómo se calcularon las cifras**: bajo los resultados se muestran las fórmulas de la parte por superficie, los pagos anticipados y el resultado.

## Plazo de reclamación

- Se cuenta desde el día en que recibiste la liquidación: 12 meses (§ 556 Abs. 3 BGB), teniendo en cuenta los festivos del estado federado que elijas.
- El resumen muestra una cuenta atrás por liquidación y distingue vencida, vence hoy, provisional (fecha de recepción aproximada) y sin fecha de recepción.
- **Avisos del navegador 30, 7 y 1 día antes del plazo** (comprobación diaria local, sin red). Pro además exporta el plazo como archivo de calendario (`.ics`) con recordatorio.
- Las liquidaciones pasan por **Borrador → Revisada → Reclamación guardada → Hecha**; al marcarla como hecha se puede añadir una nota.

## Documentos

Los tres documentos se generan en local con pdf-lib, en alemán formal, sin marca, y pueden editarse en la vista previa antes de exportarlos.

- **Carta de reclamación (PDF)**: enumera los resultados seleccionados con la petición de eliminar, corregir o explicar cada concepto, tus datos y la dirección del propietario, y un plazo de corrección (14 días por defecto). Si hay importe a pagar, se incluye por defecto un párrafo de **pago bajo reserva (unter Vorbehalt)** que se puede desactivar; también se puede añadir la solicitud de inspección de recibos (Belegeinsicht). Al exportar, la liquidación pasa a «Reclamación guardada».
- **Solicitud de inspección de recibos (Belegeinsicht, PDF)**: pide las facturas originales y los contratos de los tipos de gasto seleccionados.
- **Informe de revisión (PDF)**: tu resultado con todos los hallazgos, su significado y una propuesta de actuación.

## Media y comparación interanual (Pro)

- Coste por m² y mes frente a la media nacional del **Betriebskostenspiegel del DMB 2024**: una media estadística, no un límite legal.
- Comparación línea por línea con la liquidación del año anterior de la misma vivienda: subidas por m² y mes, conceptos nuevos y conceptos desaparecidos.
- Para comparar, añade la liquidación del año anterior de la misma vivienda.

## Importación de PDF (Pro)

- Lee **liquidaciones en PDF de texto** en la pestaña de la extensión con pdf.js incluido; las imágenes escaneadas sin capa de texto no se procesan y las cifras se introducen a mano.
- Muestra los datos de cabecera y las líneas encontradas con un nivel de confianza. **No se aplica nada hasta que confirmas**; antes de sustituir valores existentes se avisa.
- La fecha de recepción **no** se toma del PDF: introduce el día en que la carta llegó a tu buzón.

## Viviendas, ajustes y datos

- **Viviendas**: nombre, dirección, dirección del propietario/administración, estado federado, pago anticipado mensual; el historial se agrupa por vivienda.
- **Ajustes**: idioma de la interfaz (automático o uno de los seis), avisos de plazo, estado federado, tu nombre y dirección para las cartas, viviendas y gestión de datos.
- **Historial**: todas las liquidaciones por vivienda con estado, periodo y resultado, más la tabla interanual.
- **Copia de seguridad**: exporta todos los datos en JSON e impórtalos en otro dispositivo o tras reinstalar; «Eliminar todos los datos» borra todo excepto la licencia.
- **Seis idiomas de interfaz**: inglés (predeterminado), alemán, español, francés, japonés y chino. Las cartas e informes siguen en alemán.

## Privacidad y permisos

| Permiso | Para qué se usa |
|---|---|
| `storage` | Guardar en local viviendas, liquidaciones, ajustes, tus datos para las cartas, el estado de los avisos y de la licencia |
| `unlimitedStorage` | Registros locales más grandes de liquidaciones, líneas de gastos y textos guardados |
| `alarms` | Comprobación diaria local de los plazos de reclamación próximos para los avisos del navegador |
| `notifications` | Aviso local del navegador 30, 7 y 1 día antes de un plazo de reclamación |
| `https://api.annmax1983.com/*` | Solo activación y comprobación de licencias |

- Sin scripts de contenido, sin acceso a las páginas que visitas, sin permisos de `tabs`, `scripting` ni `downloads`.
- Sin analíticas, sin telemetría, sin cuenta. Las funciones gratuitas no hacen ninguna petición de red.
- Sin código remoto: todos los scripts, `pdf-lib` y `pdf.js` van incluidos en el paquete (CSP `script-src 'self'`).

## Gratis vs Pro

- **Gratis**: 1 vivienda y 1 liquidación, con todas las comprobaciones, referencias legales, importes, plazos, avisos del navegador y exportación e importación de copia JSON.
- **Pro**: viviendas y liquidaciones ilimitadas, importación de PDF de texto, comparación con la media y con el año anterior, carta de reclamación, solicitud de inspección de recibos e informe de revisión en PDF, y exportación al calendario (`.ics`). Licencia única, sin suscripción.

La licencia se comprueba como máximo cada dos horas. Sin clave de licencia no se hace ninguna petición de red; si el servidor de licencias no responde, una licencia en caché no caducada sigue funcionando.

## Compilación y pruebas

```bash
npm install
npm test                  # node --test tests/*.test.mjs
npm run locales           # comprueba los seis idiomas (claves, marcadores, longitudes)
npm run pages             # regenera index.html y privacy-policy.html desde tools/templates/
npm run build             # minifica, comprueba y escribe el zip de publish
node tools/shoot.js       # capturas para la tienda y promo.png desde la página real
```

`npm run build` se niega a crear el paquete si las versiones no coinciden, si falta un archivo referenciado por el manifiesto o una página, si a un idioma le falta una clave o si una clave `data-i18n` usada en HTML/JS no tiene mensaje.

## Límites conocidos

- Los documentos (carta de reclamación, solicitud de inspección de recibos, informe de revisión) están en alemán sea cual sea el idioma de la interfaz.
- La importación de PDF solo procesa PDF de texto; no hay OCR para escaneos.
- Las reducciones porcentuales (15 % y 3 %) son estimaciones y la comparación con la media es una media estadística, no un límite legal.
- Chrome de escritorio y Microsoft Edge (Manifest V3, Chrome 116+). Sin relación con Google ni Microsoft.
- NebenkostenLuchs ayuda a revisar una liquidación de gastos y a preparar escritos; no es asesoramiento jurídico ni sustituye la revisión de una asociación de inquilinos (Mieterverein) o de un abogado. Revisa tu contrato y busca asesoramiento antes de retener pagos.

Más herramientas y soporte: https://annmax1983.com/extensions/nebenkostenluchs
