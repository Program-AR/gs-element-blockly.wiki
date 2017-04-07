1. Comandos (`Comandos`)
   1. Comandos primitivos (`ComandosPrimitivos`). Bloques: `Poner`,`Mover`,`Sacar`,`IrAlBorde`,`VaciarTablero`,`BOOM`
   1. Procedimientos Primitivos. No tiene sentido definir un ID porque aparece cuando se definen procedimientos primitivos.
   1. Procedimientos (`Procedimientos`)
   1. Alternativas (`Alternativas`). Bloques: `AlternativaSimple`, `AlternativaCompleta`
   1. Repeticiones (`Repeticiones`). Bloques: `RepeticionSimple`, `RepeticionCondicional`
   1. Asignación (`CategoriaAsignacion`). Bloque: `Asignacion`
2. Expresiones (`Expresiones`)
   1. Expresiones literales (`Literales`). Bloques: `Color`, `Direccion`, `Numero`, `Booleano`.
   1. Expresiones primitivas (`ExpresionesPrimitivas`) Bloques: `puedeMover`, `hayBolitas`, `nroBolitas`.
   1. Funciones Primitivas.  No tiene sentido definir un ID porque aparece cuando se definen procedimientos primitivos.
   1. Funciones (`Funciones`). **Ver nota al pie**
   1. Operadores (`Operadores`). Bloques: `OperadorNumerico`, `OperadorDeComparacion`, `OperadorLogico`, `siguiente`, `previo`, `opuesto`.

**Nota sobre las funciones:** Por ahora Blockly no deja separar las funciones en 2 categorías, sí o sí todas deben estar en la misma categoría, así que por ahora se agrupan en la categoría Procedimientos. Cuando implementemos una nueva interfaz para nuestros procedimientos, podremos resolver este problema.