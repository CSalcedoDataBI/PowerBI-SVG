# Pictograma de unidades

Un pictograma en **SVG** para Power BI: bolsas de compra proporcionales a las unidades vendidas por categoría; la última bolsa se corta a su fracción.

Ficha, vista previa y medida para copiar: <https://csalcedodatabi.com/recursos/galeria-svg/pictograma-unidades>

![Pictograma de unidades](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Pictograma_Unidades.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en la página **«Pictograma de unidades»**, filtrada al año 2024.

```
Pictograma_Unidades/
├── pbip/          el informe + su modelo, en texto
├── pictograma-unidades.dax    la medida SVG, para copiar
└── Pictograma_Unidades.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia la medida `SVG Pictograma Unidades` de `pictograma-unidades.dax` y crea una medida nueva con ella.
2. Cambia `'DimProduct'[CategoryName]` por tu columna de categoría y `[Total Quantity]` por tu medida de unidades.
3. Pon su **categoría de datos** en **URL de imagen**.
4. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Filtra un año en la página.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
