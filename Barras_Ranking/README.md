# Barras de ranking

Un ranking en **SVG** para Power BI: las 10 subcategorías que más venden, con su puesto en un círculo, barras redondeadas en degradado (el top 3 resaltado), el importe y su peso en el total.

Ficha, vista previa y medida para copiar: <https://csalcedodatabi.com/recursos/galeria-svg/barras-ranking>

![Barras de ranking](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Barras_Ranking.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en la página **«Barras de ranking»**, filtrada al año 2024.

```
Barras_Ranking/
├── pbip/          el informe + su modelo, en texto
├── barras-ranking.dax    la medida SVG, para copiar
└── Barras_Ranking.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia la medida `SVG Barras Ranking` de `barras-ranking.dax` y crea una medida nueva con ella.
2. Cambia `'DimProduct'[SubCategoryName]` por tu columna de categoría y `[Total Sales]` por tu medida.
3. Pon su **categoría de datos** en **URL de imagen**.
4. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Filtra un año en la página.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
