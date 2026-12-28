# PCA de la curva de tipos del euro

Análisis de componentes principales de la curva spot AAA de la zona euro, con datos diarios del BCE de septiembre de 2004 a diciembre de 2026 y 11 vencimientos (3M a 30Y).

📓 **[Ver el notebook](pca_curva_euro.ipynb)**

![Cargas del PCA](img/cargas.png)

## Resultados

| Muestra | PC1 (nivel) | PC2 (pendiente) | PC3 (curvatura) | Total |
|---|---:|---:|---:|---:|
| Completa | 75,8% | 12,9% | 6,2% | 94,8% |
| 2004-2011 | 70,7% | 14,2% | 8,1% | 93,0% |
| 2012-2021 | 83,6% | 9,0% | 4,8% | 97,4% |
| 2022-2026 | 81,0% | 9,9% | 5,3% | 96,2% |

- **PC1 no es un desplazamiento paralelo:** el 3M apenas carga (0,04), porque el tramo corto está anclado por los tipos oficiales.
- **Los cambios de régimen no coinciden con los periodos habituales:** k-means sitúa las rupturas en febrero de 2009, julio de 2014 y octubre de 2022. El Covid no aparece como cambio de régimen.

## Ejecución

```bash
pip install -r requirements.txt
jupyter notebook pca_curva_euro.ipynb
```

Los datos se descargan del [ECB Data Portal](https://data.ecb.europa.eu/) al ejecutar, series `YC.B.U2.EUR.4F.G_N_A.SV_C_YM.SR_*`.

## Créditos

Proyecto en equipo (2 personas) para el Master in Financial Engineering and Innovation (MEFI), diciembre de 2026.
