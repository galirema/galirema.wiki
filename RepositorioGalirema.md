# Repositorio de Galirema

## Estructura de los Datos

* __"tipo de Plan"__ : En este campo de indica el tipo de plan de explotación es un campo de texto _CHAR(4)_. [[Tipo de Plan | TipodePlan]]

* __"entidad promotora"__ : Entidad o entidades que proponen el plan, es un campo de texto (_CHAR(100)_). [[Entidad promotora | EntidadPromotora]]
* __"conjunto"__ : Es un campo booleano (True/False) indica si el plan esta promovido por una sola entidad o conjuntamente por varias entidades. [[Conjunto | IndividualConjunto]]
* __"modalidad de captura"__ : es otra de las características señaladas en los planes. La referencia es muy genérica, dentro de cada modalidad de captura pueden emplearse una cierta variedad de métodos y útiles de captura. La combinación de modalidades de captura la consideramos como una modalidad nueva, ya que inicialmente no podemos ponderar el peso de cada una. [[ Modalidad de captura | ModalidadCaptura]]
* __"especies objetivo del Plan"__: Listado de las especies objetivo de captura del plan. Las especies están codificadas con el código de tres letras de la FAO seguido por la Unión Europea. [[Especies objetivo | EspeciesCaptura]] 
* __"zona de Trabajo"__ [[Zona de Trabajo|ZonaTrabajo]]
* __"días máximos de trabajo"__ [[Días máximos de Captura|DiasMaxCaptura]
* __"época de Trabajo"__ [[Época probable de Trabajo|EpocaCaptura]]
* __"puntos de control"__ [[Puntos de Control|PuntosControl]]
* __"zonas de trabajo detallada"__ [[Subzonas de Captura|SubzonasCaptura]]
* __"ide plan explotación"__ [[Código de identificación del plan de explotación|IdePlanExplotacion]]
