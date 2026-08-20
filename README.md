# 🖨️ Bitácora de Prácticas de Impresión 3D (FDM) 🚀

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=25&pause=1000&color=E53935&center=true&vCenter=true&width=650&lines=Bit%C3%A1cora+de+Impresi%C3%B3n+3D;Manufactura+Aditiva+y+Calibraci%C3%B3n;Optimizaci%C3%B3n+de+Par%C3%A1metros+FDM" alt="Typing SVG 3D Printing" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tecnolog%C3%ADa-FDM%20%2F%20FFF-red?style=for-the-badge&logo=3d&logoColor=white" />
  <img src="https://img.shields.io/badge/Material-PLA%20Rojo-E53935?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Estado-An%C3%A1lisis%20y%20Calibraci%C3%B3n-orange?style=for-the-badge" />
</p>

---

## 📌 Resumen del Proyecto

Este repositorio documenta el proceso de **impresión 3D FDM (Fused Deposition Modeling)**, enfocándose en la prueba de extrusión, adherencia de primera capa, calibración de parámetros y diagnóstico de piezas impresas.

---

## 📸 Evidencias de Laboratorio y Proceso

<table align="center">
  <tr>
    <td width="50%" align="center">
      <b>1. Proceso de Extrusión e Impresión en Cama (Direct Drive)</b><br><br>
      <i>Estructura de la cabeza extrusora depositando la primera capa sobre cama de vidrio templado.</i>
    </td>
    <td width="50%" align="center">
      <b>2. Pieza Final Impresa: Relieve Cabeza de Zorro 🦊</b><br><br>
      <i>Resultados de la pieza impresa con filamento PLA rojo, base soporte en relieve y detalle geométrico.</i>
    </td>
  </tr>
</table>

---

## 🛠️ Especificaciones Técnicas de Hardware y Filamento

| Parámetro | Detalle Térmico / Técnico |
| :--- | :--- |
| **Tecnología de Impresión** | FDM / FFF (*Fused Filament Fabrication*) |
| **Sistema de Extrusión** | Direct Drive (Extrusión Directa con Boquilla de Latón) |
| **Material Utilizado** | Filamento PLA 1.75 mm (Color Rojo) |
| **Superficie de Impresión** | Cama microperforada de vidrio templado (*Carborundum*) |
| **Temperatura Extrusor (Nozzle)** | ~200 °C - 205 °C |
| **Temperatura Cama Caliente (Bed)** | ~60 °C |

---

## 🔬 Análisis Diagnóstico del Resultado Obtenido

En la pieza final (Relieve Cabeza de Zorro) se identifican diferentes aspectos clave para mejorar mediante software laminador (*Slicer*):

<details open>
<summary><b>📋 Puntos Observados e Indicadores de Mejora (Haz clic para expandir)</b></summary>

<br>

* 🔍 **Adherencia a la Cama:**
  * La primera capa logró fijarse correctamente a la cama de vidrio, pero muestra marcas de *sub-extrusión* leve en el patrón de la base.
* ⚠️ **Patrón de Relleno y Densidad (Infill / Under-extrusion):**
  * La base plana presenta separación entre las líneas depositadas. Esto indica que se requiere ajustar la distancia Z (*Z-Offset*) o aumentar el flujo de extrusión (*Flow Rate* %).
* 🧵 **Hilos / Enredamiento (*Stringing*):**
  * Se observan pequeños hilos de filamento fino cruzando la pieza, corregible ajustando la distancia y velocidad de **retracción**.
* 🦊 **Detalle de la Figura Central:**
  * Los contornos de la cabeza de zorro se definieron adecuadamente con buena precisión de forma en la parte superior.

</details>

---

## 📈 Plan de Calibración Recomendado

```
[ PASOS PARA OPTIMIZAR LA IMPRESIÓN ]

1. Ajuste de Z-Offset   ──► Pegar ligeramente más la boquilla a la cama en capa 1.
2. Calibración de Pasos ──► Ajustar E-Steps del motor del extrusor.
3. Prueba de Retracción ──► Reducir hilos (Stringing) aumentando 0.5mm la retracción.
4. Altura de Capa       ──► Usar 0.16mm o 0.20mm para un acabado más uniforme.
```

---

## 🚀 Próximos Pasos

- [x] Primera prueba de impresión con modelo de relieve.
- [ ] Calibración fina de nivelación de cama (4 puntos).
- [ ] Impresión de cubo de calibración 20x20mm.
- [ ] Ajuste del parámetro de extrusión en Ultimaker Cura / PrusaSlicer.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=E53935&height=100&section=footer"/>
</p>
