# Fundamentos de hardware · del circuito al almacenamiento

![ASIR · Lógica digital · RAID](docs/images/tecnologias.svg)

Doce documentos conectan tres decisiones de ingeniería. Cómo describir el comportamiento de un circuito, cómo comprobar un equipo y cómo justificar la elección de almacenamiento para una carga determinada.

## Guía de los documentos

| Documento | Qué conviene observar |
|:---|:---|
| [Lógica digital](PracticaPuertasLogicas-RafaOsunaVentura.pdf) | La práctica de puertas permite contrastar una función con las combinaciones de entrada y salida de su tabla de verdad. |
| [Instrumentación](UsodelMult%C3%ADmetro-RafaOsunaVentura.pdf) | La memoria de ocho páginas documenta el uso del instrumento. Para interpretar una lectura hacen falta la magnitud, la escala y el punto de medida. |
| [Selección de componentes](PresupuestoPC-RafaOsunaVentura.pdf) | El presupuesto reúne la configuración propuesta. Conviene revisar compatibilidad y coste por componente antes de comparar el importe global. |
| [Redundancia](PracticaRaid-RafaOsunaVentura.pdf) | La práctica y los exámenes permiten diferenciar capacidad útil y tolerancia a fallos. La memoria de almacenamiento masivo amplía la comparación a servidores. |

**Material complementario** · [Servidores de Almacenamiento Masivo-RafaOsunaVentura.pdf](Servidores%20de%20Almacenamiento%20Masivo-RafaOsunaVentura.pdf)

## Recorrido de lectura

```mermaid
flowchart LR
    A["Función lógica"] --> B["Componentes"]
    B --> C["Comprobación"]
    C --> D["Selección del sistema"]
```

## Cómo explorar la entrega

Abre las prácticas con un lector PDF. Para estudiar almacenamiento, combina la práctica de RAID con `Servidores de Almacenamiento Masivo-RafaOsunaVentura.pdf`. Anota número de unidades, capacidad de cada una y espacio aprovechable.

### Caso de análisis

Como ejemplo de cálculo, dos discos iguales de 1 TB en espejo ofrecen aproximadamente 1 TB útil antes de formatear. La misma cifra de capacidad por sí sola no indica cuánto tardaría en reconstruirse el conjunto.

## Auditoría del presupuesto histórico

La suma de las nueve partidas de `PresupuestoPC` permite distinguir el coste de la plataforma, los gráficos y el almacenamiento. Los importes corresponden al ejercicio original.

| Subsistema | Partidas | Subtotal | Comprobación antes del montaje |
|:---|:---|---:|:---|
| Chasis y alimentación | Nox Hummer MC (49 €) y Corsair RM850i (159 €) | 208,00 € | Formato de la placa y conectores de alimentación |
| Plataforma | Asus Rampage V Extreme/U3.1 (399,99 €), i7-6850K (579 €) y DDR4 2 × 8 GB (201 €) | 1.179,99 € | Zócalo, versión de BIOS y disposición de módulos |
| Gráficos | Gigabyte GTX 1080 | 529,99 € | Longitud disponible con radiador instalado |
| Refrigeración | Corsair H115i | 149,00 € | Anclaje y espacio para el radiador |
| Almacenamiento | Samsung 850 EVO de 250 GB (93,95 €) y disco de 2 TB (73,95 €) | 167,90 € | Bahías, alimentación y puertos de datos |
| **Total calculado** | | **2.234,88 €** | |

## Simplificación de la función lógica

La expresión `a’b’c + a’bc’ + ab’c + abc’` agrupa los términos en `(a’ + a)(b’c + bc’)`. Al sustituir el primer factor por 1 queda `b XOR c`. Así, con `b` y `c` distintos, cambiar `a` mantiene la salida a 1.

## Verificación y límites

Se revisaron doce documentos (73 páginas) y se recalculó el presupuesto. La compatibilidad física y las mediciones del equipo quedan sin ensayar.

**Próximo paso.** Contrastar formatos y dimensiones con las fichas exactas de los componentes y fechar cada precio si se actualiza el presupuesto.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
