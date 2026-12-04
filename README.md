# 🧩 Librerías de componentes electrónicos | Altium Designer

**Diseño y Prototipado Electrónico · Ingeniería Mecatrónica**  
Universidad Tecnológica de Pereira | Santiago Patiño Ramírez | 2026

![Altium Designer](https://img.shields.io/badge/Altium-Designer-A5915F?style=flat-square)
![ECAD](https://img.shields.io/badge/ECAD-Schematic%20%26%20PCB-18794E?style=flat-square)
![Modelos](https://img.shields.io/badge/3D-STEP-3569A8?style=flat-square)

> Una colección de recursos reutilizables para el diseño esquemático, la implementación de PCB y la representación tridimensional de componentes electrónicos.

## 📚 Acerca del repositorio

Este repositorio centraliza las librerías de componentes utilizadas en proyectos académicos desarrollados con Altium Designer. Reúne símbolos esquemáticos, huellas de PCB, librerías integradas y modelos tridimensionales, según los recursos disponibles para cada componente.

La organización permite reutilizar los componentes en nuevos diseños y mantener las librerías de forma independiente de los archivos de cada proyecto.

## 🔌 Explora las librerías

| Carpeta | Contenido |
| :--- | :--- |
| [🎵 Audio](Audio/) | Componentes de audio. |
| [🎛️ Resistors-potenciometers](Resistors-potenciometers/) | Resistencias y potenciómetros. |
| [⚡ SY8205FCC](SY8205FCC/) | Regulador DC/DC reductor. |
| [🔋 63MXG10000MEFCSN35X40](ul_63MXG10000MEFCSN35X40/) | Capacitor electrolítico Rubycon, 10 000 µF. |
| [🧲 HCM1A1707V2-680-R](ul_HCM1A1707V2-680-R/) | Inductor de potencia Eaton, 68 µH. |
| [🔄 KBPC3510W](ul_KBPC3510W/) | Puente rectificador. |
| [➖ LM2576HVS-12/NOPB](ul_LM2576HVS-12-NOPB/) | Regulador conmutado de salida fija. |
| [➡️ SS34-E3/9AT](ul_SS34-E3-9AT/) | Diodo Schottky Vishay. |

La tabla destaca las carpetas actualizadas y añadidas durante el proyecto de fuente multisalida.

## 🛠️ Formatos de archivo

| Extensión | Descripción |
| :--- | :--- |
| `.SchLib` | Símbolos para el diseño esquemático. |
| `.PcbLib` | Huellas y geometrías para el diseño de PCB. |
| `.LibPkg` | Proyecto de librería integrable. |
| `.IntLib` | Librería integrada compilada, lista para incorporar a Altium. |
| `.step` / `.stp` | Geometría tridimensional del componente. |

## 🚀 Cómo utilizar las librerías

1. Descarga o clona este repositorio desde GitHub.
2. Abre Altium Designer y localiza el archivo `.IntLib` de la librería de interés.
3. Instala la librería desde el panel **Components** y las preferencias de librerías disponibles en Altium.
4. Selecciona el componente e incorpóralo al esquemático. Las librerías fuente `.SchLib` y `.PcbLib`, cuando están incluidas, permiten consultar y editar los símbolos y las huellas.

Los archivos compilados de algunas librerías se encuentran en la carpeta `Project Outputs for ...` de su respectivo proyecto de librería.

## ⚡ Proyecto asociado

### [Fuente de alimentación multisalida](https://github.com/santiagopatino2-cyber/Proyect_1_Power_Supply)

Proyecto académico de una fuente con cinco salidas de alimentación, desarrollado en Altium Designer. El repositorio asociado reúne el diseño electrónico, la documentación técnica y los archivos de fabricación y representación mecánica.

Las librerías se mantienen aquí como recursos independientes y reutilizables.

## 🎓 Créditos

**Organización e integración:** Santiago Patiño Ramírez  
**Programa:** Ingeniería Mecatrónica  
**Asignatura:** Diseño y Prototipado Electrónico  
**Universidad Tecnológica de Pereira — 2026**

Los modelos de terceros conservan sus respectivos créditos y condiciones de uso; consulta los archivos de información incluidos en sus carpetas. La recopilación no implica autoría de todos los modelos.

---

*Del símbolo esquemático al diseño físico de la PCB · Recursos para el prototipado electrónico.*
