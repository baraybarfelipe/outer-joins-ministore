# outer-joins-ministore
1)En la consulta 1: usé left join, ya que trae todos los campos de la primer tabla citada, coincidan o no con la cláusula ON indicada de la tabla de la derecha
2)En la consulta 2: Use right join ya que los datos que necesitaban eran los de las ventas (tabla derecha) que coincidan con la clave primaria de la tabla de productos (izquierda) (filtre usando WHERE)
3)En la consulta 1, los valores NULL, representan los productos que no tuvieron ventas.
En la consulta 2, representan las ventas cuyos productos no se relacionan con ninguno en la tabla Productos.
4)Full Outer Join lo usaría para analizar mis datos y encontrar errores de carga, faltantes y comprender la integridad de los datos para definir la realidad de la eficacia del análisis.
