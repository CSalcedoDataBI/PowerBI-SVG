# Pendiente anual

Una pendiente en **SVG** para Power BI: cada categoría del año anterior al año elegido, en una escala común, verde si sube y roja si baja, con flecha y porcentaje en una píldora.

Ficha, vista previa y medida para copiar: <https://csalcedodatabi.com/recursos/galeria-svg/pendiente-anual>

![Pendiente anual](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Pendiente_Anual.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el visual está en la página **«Pendiente anual»**, filtrada al año 2024.

```
Pendiente_Anual/
├── pbip/          el informe + su modelo, en texto
├── pendiente-anual.dax    la medida SVG, para copiar
└── Pendiente_Anual.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Copia la medida `SVG Pendiente Anual` de `pendiente-anual.dax` y crea una medida nueva con ella.
2. Cambia `'DimProduct'[CategoryName]` por tu columna de categoría, y `[Total Sales]` y `[Sales PY]` por tus medidas del año y del año anterior.
3. Pon su **categoría de datos** en **URL de imagen**.
4. Añade un visual **Imagen** → Formato → Imagen → **Seleccionar desde datos** → la medida. Filtra un año en la página.

Sin visuales personalizados: solo DAX y el visual Imagen nativo.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
