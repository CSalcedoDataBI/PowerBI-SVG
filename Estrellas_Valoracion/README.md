# Estrellas de valoración

Una valoración en **SVG** para Power BI: de ½ a 5 estrellas doradas por subcategoría según su margen, en tarjetas a dos columnas, con medias estrellas limpias.

Ficha, vista previa y medida para copiar: <https://csalcedodatabi.com/recursos/galeria-svg/estrellas-valoracion>

![Estrellas de valoración](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Estrellas_Valoracion.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en la página **«Estrellas de valoración»**, filtrada al año 2024.

```
Estrellas_Valoracion/
├── pbip/          el informe + su modelo, en texto
├── estrellas-valoracion.dax    la medida SVG, para copiar
└── Estrellas_Valoracion.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia la medida `SVG Estrellas Valoracion` de `estrellas-valoracion.dax` y crea una medida nueva con ella.
2. Cambia `'DimProduct'[SubCategoryName]` por tu columna y `[Margin %]` por la medida que puntúa (la mejor recibe 5 estrellas, la peor ½).
3. Pon su **categoría de datos** en **URL de imagen**.
4. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Filtra un año en la página.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
