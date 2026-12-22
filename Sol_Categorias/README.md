# Sol de categorías

Un sunburst en **SVG** para Power BI: el anillo interior reparte las ventas por **categoría** y el exterior por sus **subcategorías**, de mayor a menor y en el sentido del reloj. Cada categoría tiene su color y sus subcategorías lo repiten en tonos más claros. Al lado, el peso de cada categoría y su subcategoría más grande.

![Sol de categorías](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Sol_Categorias.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en dos páginas filtradas al año 2024:

- **«Español»**: textos en español y números con formato es-CO.
- **«English»**: el mismo dibujo en inglés.

Los nombres de categoría y subcategoría salen tal como están en el modelo (en inglés en Contoso).

```
Sol_Categorias/
├── pbip/                el informe + su modelo, en texto
├── sol-categorias.dax   las dos medidas SVG (inglés y su gemela ES), para copiar
└── Sol_Categorias.zip   todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia `SVG Category Sunburst ES` (o la de inglés) de `sol-categorias.dax` y crea una medida nueva con ella.
2. Cambia `'DimProduct'[CategoryName]` y `'DimProduct'[SubCategoryName]` por tus dos niveles (padre e hijo) y `[Total Sales]` por tu medida.
3. Pon su **categoría de datos** en **URL de imagen**.
4. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Responde a los filtros de la página: un año, una tienda, un canal.

Funciona mejor con hasta 8 categorías (la leyenda muestra 8). Las subcategorías muy pequeñas se dibujan sin nombre.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
