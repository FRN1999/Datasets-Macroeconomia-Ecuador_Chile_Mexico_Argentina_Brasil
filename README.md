# Evolución Macroeconómica Comparada en América Latina (1985–2025)

**Pregunta central:** *¿Por qué Chile se distanció del resto de la región en estos 40 años y qué lección deja para Ecuador?*

Repositorio que contiene las bases de datos oficiales (Banco Mundial, FMI y PNUD), los notebooks de limpieza y visualización en Google Colab, y los gráficos finales del informe.

---

## Estructura del repositorio

```text
macro-latam-1985-2025/
├── data/
│   ├── raw/                             # Bases originales sin modificar (respaldo)
│   │   ├── wdi_data.csv                 # Banco Mundial (WDI) - 5 indicadores
│   │   ├── wdi_metadata.csv             # Metadatos y definiciones WDI
│   │   ├── undp_hdi_2026.csv            # PNUD - Índice de Desarrollo Humano (1990–2025)
│   │   └── imf_weo_oct2026.xlsx         # FMI (WEO Oct 2026) - Deuda pública e Inflación ARG
│   └── processed/                       # Base maestra limpia y lista para graficar
│       └── base_maestra_latam.csv       # (Se genera desde el notebook de limpieza)
├── notebooks/
│   └── T2_Grupo#_datos.ipynb            # Notebook principal (limpieza + 7 gráficos)
├── figures/                             # Gráficos finales exportados en PNG (300 dpi)
├── docs/
│   └── T2_Plantilla_Informe_Macroeconomia.docx
└── README.md
```

---

## Fuentes oficiales y notas de datos

1. **Banco Mundial — World Development Indicators (WDI):**
   * Series: `NY.GDP.MKTP.KD.ZG` (Crecimiento PIB real), `NY.GDP.PCAP.KD` (PIB per cápita), `FP.CPI.TOTL.ZG` (Inflación IPC), `SL.UEM.TOTL.ZS` (Desempleo OIT, desde 1991), `BN.CAB.XOKA.GD.ZS` (Cuenta corriente).
   * *Notas:* Eliminar filas de pie de página al cargar. Ecuador presenta deflación en 2018 (-0.22 %) y 2020 (-0.34 %), lo que requiere escala `symlog` o desplazamiento positivo en el gráfico logarítmico.
2. **FMI — World Economic Outlook (Octubre 2026):**
   * Hoja `Countries`: `GGXWDG_NGDP` (Deuda pública bruta, % del PIB; inicios entre 1991 y 2001 según país) y `PCPIPCH` (Inflación para rescatar Argentina 1998–2013 y 2025).
   * *Nota Argentina:* Completar 1985–1997 y 2014–2016 con BCRA/INDEC/IPC Congreso y documentar la intervención del INDEC (2007–2015).
3. **PNUD — Human Development Report (HDR 2026):**
   * Serie: `Human Development Index (value)` (1990–2025, 0 vacíos).


