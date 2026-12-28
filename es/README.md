# PCA de la curva de tipos del euro

[English version](../README.md)

Análisis de la curva spot AAA de la zona euro con datos diarios del BCE, de septiembre de 2004 a diciembre de 2026. Un PCA resume los movimientos de once plazos en tres factores, y k-means separa los regímenes por los que ha pasado la curva.

**[Ver el notebook](pca_curva_euro.ipynb)**

![Regímenes de la curva según k-means](img/regimenes.png)

## Resultados

| Muestra | PC1 (nivel) | PC2 (pendiente) | PC3 (curvatura) | Total |
|---|---:|---:|---:|---:|
| Completa | 75,8% | 12,9% | 6,2% | 94,8% |
| 2004-2011 | 70,7% | 14,2% | 8,1% | 92,9% |
| 2012-2021 | 83,6% | 9,0% | 4,8% | 97,3% |
| 2022-2026 | 81,0% | 9,9% | 5,3% | 96,2% |

- El nivel no es un desplazamiento paralelo. El 3 meses apenas se mueve con él (carga de 0,04) porque sigue a los tipos oficiales.
- La curva cambió de régimen en febrero de 2009, julio de 2014 y octubre de 2022. El Covid no aparece como cambio.
- La silueta prefiere dos regímenes. Usamos tres porque separan la postcrisis de los tipos negativos, y el notebook explica qué se pierde.
- Calcular una cobertura del 10 años solo con días del mismo régimen no la mejora: elimina el 71,5% del riesgo fuera de muestra, frente al 76,0% con toda la historia.

## Ejecución

```bash
pip install -r ../requirements.txt
jupyter notebook pca_curva_euro.ipynb
```

Los datos se descargan del [ECB Data Portal](https://data.ecb.europa.eu/) al ejecutar, series `YC.B.U2.EUR.4F.G_N_A.SV_C_YM.SR_*`.

## Créditos

Proyecto en equipo (2 personas) para el Master in Financial Engineering and Innovation (MEFI), diciembre de 2026. Los apartados 6.1, 6.3, 6.4, 6.6 y 7.1 se añadieron después de la entrega.
