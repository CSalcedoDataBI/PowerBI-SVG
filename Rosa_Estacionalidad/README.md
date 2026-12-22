# Rosa de estacionalidad

Una rosa en **SVG** para Power BI: un pétalo por mes del año elegido, con el **área proporcional a las ventas del mes**. El mes pico sale resaltado, los meses por encima de la media en un azul más fuerte, y un arco punteado marca el mismo mes del año anterior. Al lado, el mes pico, el más flojo, el peso del segundo semestre y el año frente al anterior.

![Rosa de estacionalidad](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Rosa_Estacionalidad.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en dos páginas filtradas al año 2024:

- **«Español»**: textos en español y números con formato es-CO.
- **«English»**: el mismo dibujo en inglés.

```
Rosa_Estacionalidad/
├── pbip/                     el informe + su modelo, en texto
├── rosa-estacionalidad.dax   las dos medidas SVG (inglés y su gemela ES), para copiar
└── Rosa_Estacionalidad.zip   todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia `SVG Seasonality Rose ES` (o la de inglés) de `rosa-estacionalidad.dax` y crea una medida nueva con ella.
2. Cambia `[Total Sales]` y `[Sales PY]` por tu medida y la del año anterior, y `'DimDate'[Year]` y `'DimDate'[Month]` por el año y el número de mes (1–12) de tu tabla de fechas.
3. Si bajar es lo bueno (costes, devoluciones), pon `VAR _polarity = -1`: el verde y el rojo se invierten.
4. Pon su **categoría de datos** en **URL de imagen**.
5. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Filtra **un año** en la página: sin año, la medida te lo pide.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
