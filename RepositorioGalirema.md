# Repositorio de Galirema

## Estructura de los Datos

1. __"tipo de Plan"__ : En este campo de indica el tipo de plan de explotación es un campo de texto _CHAR(4)_. [[Tipo de Plan | TipodePlan]]

1. __"entidad promotora"__ : Entidad o entidades que proponen el plan, es un campo de texto (_CHAR(100)_). [[Entidad promotora | EntidadPromotora]]

1. __"conjunto"__ : Es un campo booleano (True/False) indica si el plan esta promovido por una sola entidad o conjuntamente por varias entidades. [[Conjunto | IndividualConjunto]]

1. __"modalidad de captura"__ : es otra de las características señaladas en los planes. La referencia es muy genérica, dentro de cada modalidad de captura pueden emplearse una cierta variedad de métodos y útiles de captura. La combinación de modalidades de captura la consideramos como una modalidad nueva, ya que inicialmente no podemos ponderar el peso de cada una. [[ Modalidad de captura | ModalidadCaptura]]

1. __"especies objetivo del Plan"__: Listado de las especies objetivo de captura del plan. Las especies están codificadas con el código de tres letras de la FAO seguido por la Unión Europea. [[Especies objetivo | EspeciesCaptura]] 

1. __"zona de Trabajo"__: Enunciado resumido de la zona donde son validas las normas de explotación. [[Zona de Trabajo|ZonaTrabajo]]

1. __"días máximos de trabajo"__: Numero máximo de días de captura permitidos por el plan de explotación.  [[Días máximos de Captura|DiasMaxCaptura]]

1. __"época de Trabajo"__: Meses en los que se desarrollarán los días de captura. [[Época probable de Trabajo|EpocaCaptura]]

1. __"puntos de control"__: Lugares donde se realiza los trabajos de control de la captura. [[Puntos de Control|PuntosControl]]

1. __"zonas de trabajo detallada"__: Descripción ampliada de las zona donde se realizará la captura que será regida por las normas del plan de explotación, también incluye el campo «CODIGO» de los metadatos del GIS __SIGREMAR__.  [[Subzonas de Captura|SubzonasCaptura]]

1. __"ide plan explotación"__: Identificador único generado por el proyecto _Galirema_ para cada plan anual de explotación y así diferenciarlo de los demás. [[Código de identificación del plan anual de explotación|IdePlanExplotacion]]
