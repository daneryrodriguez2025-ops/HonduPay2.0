# HondUPay 2.0 — Demo web

## Uso local y GitHub Pages
1. Descomprima HondUPay-2.0.zip.
2. Abra index.html en Chrome, Edge o Firefox. No necesita instalar paquetes ni conectarse a Internet.
3. Para GitHub Pages, suba los archivos descomprimidos a la raíz de un repositorio suyo y active Pages desde la rama principal. No se ha publicado nada.

## Prueba guiada
- Inicie sesión con Persona natural o jurídica, o use registro simulado.
- Consulte IP por DNI, RTN o clave institucional DEMO-001.
- Agregue Matrícula vehicular (L180) y Tasas registrales (L293): subtotal L473, comisión L52, total L525.
- Elija tarjeta, cuenta, billetera o producto vinculado. Todos los datos son ficticios. Código de prueba 246810.
- Confirme, consulte historial, descargue el comprobante HTML o imprima a PDF.
- Repita la consulta: no podrá pagar dos veces la misma obligación.
- Pruebe rechazo, historial, modo oscuro, calendario y reinicio en Ayuda.

## Alcance y limitaciones
26 servicios de 8 instituciones y 15 bancos del documento, sin Bancofinter ni Banco de Honduras. Los importes son ficticios salvo matrícula UNAH de reingreso (L270, fuente institucional consultada el 5 de diciembre de 2026: https://www.unah.edu.hn/estudiantes/registro/). INM publica requisitos y tarifas variables; no se aplica conversión de moneda sin tasa verificada. Todas las obligaciones y vencimientos son ficticios.

El logo se extrajo del material gráfico original del documento. No hay integración bancaria, SMS real, biometría, pasarela, servidor, autenticación real, saldo ni conciliación. El historial es local al navegador; no reemplaza una base de datos segura. La verificación del comprobante es por referencia en Ayuda, no por QR. Las billeteras tienen autorización simulada. Las fuentes externas requieren Internet para abrirse, pero no para usar el demo.

## Validación
Pruebas automatizadas de lógica y render HTML: 26 servicios, 15 bancos; acceso natural, consulta DNI, adición de dos obligaciones, rechazo de adición duplicada, total L525, confirmación y persistencia, bloqueo de segundo pago, generación de navegación. No se realizó prueba visual en un navegador completo.
