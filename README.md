# PowerBI-SVG | Visuales SVG para Power BI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![YouTube](https://img.shields.io/badge/YouTube-Channel-FF0000?logo=youtube)](https://www.youtube.com/@CSalcedoDataBI)

Medidas **SVG** para Power BI: una medida DAX que devuelve una imagen `data:image/svg+xml`, con la categoría **URL de imagen**, que el visual **Imagen** nativo dibuja y que responde a filtros y segmentadores. Sin visuales personalizados. Hermano de [PowerBI-Deneb](https://github.com/CSalcedoDataBI/PowerBI-Deneb) y [PowerBI-HTML](https://github.com/CSalcedoDataBI/PowerBI-HTML).

Galería con vista previa: <https://csalcedodatabi.com/recursos/galeria-svg/>

<p align="center"><a href="Barras_Ranking/"><img src="Barras_Ranking/preview.png" width="100%" alt="Barras de ranking"></a></p>

## Qué trae cada carpeta

```
Nombre_Del_Visual/
├── README.md              qué responde, qué campos necesita, cómo conectarlo a tus datos
├── pbip/Nombre_Del_Visual.*  el informe sobre el maestro Contoso-Retail (2023–2024), en texto
├── <visual>.dax           la medida SVG suelta, para copiar
└── Nombre_Del_Visual.zip  todo lo anterior
```

## Cómo se usa

1. Descarga el `.zip` de la carpeta y descomprímelo.
2. Abre `pbip/Nombre_Del_Visual.pbip` en Power BI Desktop y pulsa **Actualizar** la primera vez (lee los datos de SampleDataSets).
3. El visual está en su página; el README de la carpeta dice qué medida copiar y qué campos cambiar.

## Visuales

Haz clic en una imagen para abrir su carpeta: README, medida DAX y PBIP.

<table>
<tr><td align="center" width="50%"><a href="Barras_Ranking/"><img src="Barras_Ranking/card.png" width="100%" alt="Barras de ranking"></a><br><b><a href="Barras_Ranking/">Barras de ranking</a></b></td><td align="center" width="50%"><a href="Pendiente_Anual/"><img src="Pendiente_Anual/card.png" width="100%" alt="Pendiente anual"></a><br><b><a href="Pendiente_Anual/">Pendiente anual</a></b></td></tr>
<tr><td align="center" width="50%"><a href="Pictograma_Unidades/"><img src="Pictograma_Unidades/card.png" width="100%" alt="Pictograma de unidades"></a><br><b><a href="Pictograma_Unidades/">Pictograma de unidades</a></b></td><td align="center" width="50%"><a href="Estrellas_Valoracion/"><img src="Estrellas_Valoracion/card.png" width="100%" alt="Estrellas de valoración"></a><br><b><a href="Estrellas_Valoracion/">Estrellas de valoración</a></b></td></tr>
<tr><td align="center" width="50%"><a href="Rosa_Estacionalidad/"><img src="Rosa_Estacionalidad/card.png" width="100%" alt="Rosa de estacionalidad"></a><br><b><a href="Rosa_Estacionalidad/">Rosa de estacionalidad</a></b></td><td align="center" width="50%"><a href="Sol_Categorias/"><img src="Sol_Categorias/card.png" width="100%" alt="Sol de categorías"></a><br><b><a href="Sol_Categorias/">Sol de categorías</a></b></td></tr>
</table>

**Did this help you?** Tell me what worked and what did not: [open an issue](https://github.com/CSalcedoDataBI/PowerBI-SVG/issues/new/choose). Spanish is welcome too.

## Licencia

MIT. Úsalo, cámbialo y compártelo; se agradece la mención.

---

<div align="center">

[![Sitio](https://img.shields.io/badge/Sitio-csalcedodatabi.com-1F3A5F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://csalcedodatabi.com)
[![Blog](https://img.shields.io/badge/Blog-art%C3%ADculos-1F3A5F?style=for-the-badge&logo=rss&logoColor=white)](https://csalcedodatabi.com/blog)
[![Galería Deneb](https://img.shields.io/badge/Galer%C3%ADa-Deneb-1F3A5F?style=for-the-badge&logo=json&logoColor=white)](https://csalcedodatabi.com/deneb)
[![Galería SVG](https://img.shields.io/badge/Galer%C3%ADa-SVG-1F3A5F?style=for-the-badge&logo=svg&logoColor=white)](https://csalcedodatabi.com/recursos/galeria-svg/)
[![Galería HTML](https://img.shields.io/badge/Galer%C3%ADa-HTML-1F3A5F?style=for-the-badge&logo=html5&logoColor=white)](https://csalcedodatabi.com/recursos/galeria-html/)

[![YouTube](https://img.shields.io/badge/YouTube-Canal-1F3A5F?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@CSalcedoDataBI)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil-1F3A5F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik00Ljk4IDMuNWEyLjUgMi41IDAgMSAxIDAgNSAyLjUgMi41IDAgMCAxIDAtNXpNMyA5aDR2MTJIM3pNOSA5aDMuOHYxLjdoLjFjLjUtMSAxLjgtMiAzLjgtMiA0IDAgNC44IDIuNiA0LjggNlYyMWgtNHYtNS42YzAtMS4zIDAtMy0xLjktM3MtMi4xIDEuNC0yLjEgMi45VjIxSDl6Ii8%2BPC9zdmc%2B&logoColor=white)](https://www.linkedin.com/in/cristobal-salcedo)
[![Contacto](https://img.shields.io/badge/Contacto-correo-1F3A5F?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contacto@csalcedodatabi.com)

</div>