<div align="center">

# TA-IC-02

**Investigación individual: NewSQL frente a NoSQL**

![UTEQ](https://img.shields.io/badge/UTEQ-Ingenier%C3%ADa%20de%20Software-1f6feb?style=flat-square)
![Asignatura](https://img.shields.io/badge/Aplicaciones%20Distribuidas-ISR--701-8957e5?style=flat-square)
![Comparación](https://img.shields.io/badge/CockroachDB-Cassandra-e36209?style=flat-square)
![LaTeX](https://img.shields.io/badge/LaTeX-pdflatex%20%2B%20biber-008080?style=flat-square&logo=latex&logoColor=white)

</div>

---

Séptimo nivel, paralelo A · SPA 2026-2027 · Actividad formativa individual que prepara TA-IND-03 y GA-PE-U3. Compara CockroachDB y Apache Cassandra y elige uno para el SSDC, el PFC del equipo.

Autor: Eduardo David Reinoso Vélez (ereinosov@uteq.edu.ec)

Docente: Gleiston Cicerón Guerrero Ulloa, PhD

Cierre: sábado 2 de enero de 2027, 23:59

Repositorio: https://github.com/ereinosov/app-dist-form-ic-02

## Estructura

```
app-dist-form-ic-02/
├── main.tex          # Archivo principal del informe
├── referencias.bib   # Referencias en formato IEEE (biblatex)
├── main.pdf          # PDF compilado
├── .gitignore
└── README.md
```

## Compilación

Requisitos: MiKTeX o TeX Live con `pdflatex` y `biber`. Entorno usado: Windows, MiKTeX 25.12, TeXstudio.

Desde la carpeta raíz del repositorio, ejecutar en este orden:

```
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `main.pdf`. Paquetes que carga `main.tex`: `inputenc`, `fontenc`, `lmodern`, `babel` (spanish), `geometry`, `csquotes`, `array`, `tabularx`, `booktabs`, `hyperref` y `biblatex` (backend `biber`, estilo `ieee`). MiKTeX los instala solos; en TeX Live deben estar instalados.
