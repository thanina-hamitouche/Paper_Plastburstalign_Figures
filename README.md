# Paper_Plastburstalign_Figures
Code for generating publication-quality figures and tables for the manuscript.

### Features
- PNG exports use at least 300 dpi; SVG and PDF exports remain vector graphics.
- Figure scripts append the current date (`__YYYY_MM_DD`) to PNG, SVG, and PDF filenames.
- Figures target a 7.2-inch width when practical, with larger widths retained for dense layouts. Figure 3 remains approximately 20 inches wide to preserve the readability of its existing labels.
- Figure typography is defined in `figure_typography.json`: Arial is preferred, with the listed alternatives used when Arial is unavailable. Figure 4 and supplemental figure 1 use 14 pt axis labels and titles, 13 pt tick labels and legends, and 17 pt row letters. Figure 5 uses 12 pt axis labels and titles, and 11 pt tick labels, legends, and annotations.


### Figure 1: Average yearly growth of plastid genome records and plastid genome publications
_Purpose: This figure illustrates that plastid genomics remains an active research field with sustained annual publication output and a rapidly expanding body of available genomes. The scale of available genomes now necessitates specialized software (namely ours!) that is capable of efficiently processing and analyzing thousands of plastid genomes simultaneously._

The growth annotations average annual additions over the displayed years; cumulative totals include data from 2016 onward.

```bash
Rscript "CODE_Figure1_AccumulationGraph.R" \
  --input-records "./input_data/DATA_Compilation_of_all_plastid_genomes__2026_06_01.tsv" \
  --input-csv "./input_data/DATA_Compilation_of_plastome_publications__2026_10_25.csv" \
  --start-date "2016-01-01" \
  --end-date "2025-12-31" \
  --output-prefix "./VIZ_Figure1_AccumulationGraph/Figure1_AccumulationGraph"
```
![Combined accumulation graph](VIZ_Figure1_AccumulationGraph/Figure1_AccumulationGraph.png)

---

### Figure 2: Schematic overview of what the software does
_Purpose: This figure illustrates for readers with no prior knowledge of the subject the purpose and functionality of the software using a dataset of three simplistic plastid genomes._

```bash
python CODE_Figure2_MethodOverview.py \
  --output-prefix ./VIZ_Figure2_MethodOverview/Figure2_MethodOverview
```
![Schematic of the script purpose](VIZ_Figure2_MethodOverview/Figure2_MethodOverview.png)

---

### Figure 3: Workflow
_Purpose: This figure provides an overview of the plastburstalign workflow, from annotated plastid genomes and optional configuration through sequence extraction and filtering, parallel multiple sequence alignment, and aligned outputs._

```bash
python CODE_Figure3_OverviewWorkflow.py \ 
  --output-prefix ./VIZ_Figure3_OverviewWorkflow/Figure3_WorkflowOverview
```
![Workflow image](VIZ_Figure3_OverviewWorkflow/Figure3_WorkflowOverview.png)

---

### Figure 5: Workstation benchmarking by dataset
_Purpose: This figure compares wall-clock time, speedup, parallel efficiency, and peak RSS across extraction modes for each dataset._

Columns use the dataset colors from supplemental figure 1; markers and line styles distinguish cds, int, and igs extraction. Rows A–D show wall-clock time, speedup, efficiency, and peak RSS. Panels in each row share a y-axis scale, and thread counts use a log2 x-axis.

```bash
python CODE_Figure5_Benchmarking_Workstation__by_dataset.py \
  --input-csv ./input_data/DATA_Benchmarking_on_Workstation__2026_11_24.csv \
  --output-prefix ./VIZ_Figure5_Benchmarking_Workstation__by_dataset/Figure5_Benchmarking_Workstation__by_dataset
```
![Workstation benchmarking by dataset](VIZ_Figure5_Benchmarking_Workstation__by_dataset/Figure5_Benchmarking_Workstation__by_dataset__2026_11_26.png)

---

### Figure 4: Wall-clock time overview (Workstation)
_Purpose: This figure illustrates the speed gains achieved through multithreading the alignment._

Duration labels are stacked in value order at each thread count, with leader lines linking them to their points.

```bash
python CODE_Figure4_WallclockTimeOverview_Workstation.py \
  --input-csv ./input_data/DATA_Benchmarking_on_Workstation__2026_11_24.csv \
  --output-prefix ./VIZ_Figure4_WallclockTimeOverview_Workstation/Figure4_WallclockTimeOverview_Workstation
```
![Visualization of speed improvements](VIZ_Figure4_WallclockTimeOverview_Workstation/Figure4_WallclockTimeOverview_Workstation__2026_11_26.png)

---

### Suppl. Figure 1: Workstation benchmarking by extraction mode
_Purpose: This figure illustrates the differences in wall-clock time, PeakRSS, speedup, and CPU utilization across the datasets through multithreading._

Columns represent the extraction modes; rows A–D show wall-clock time, speedup, efficiency, and peak RSS. All panels in each metric row share a y-axis scale for comparison across modes. Thread counts use a log2 x-axis.

```bash
python CODE_VIZ-FUTURE_Benchmarking_Workstation__by_extraction_mode.py \
  --input-csv ./input_data/DATA_Benchmarking_on_Workstation__2026_11_24.csv \
  --output-prefix ./VIZ_VIZ-FUTURE_Benchmarking_Workstation__by_extraction_mode/VIZ-FUTURE_Benchmarking_Workstation__by_extraction_mode
```
![Visualization of factors across datasets](VIZ_VIZ-FUTURE_Benchmarking_Workstation__by_extraction_mode/VIZ-FUTURE_Benchmarking_Workstation__by_extraction_mode__2026_11_26.png)

---

### Suppl. Figure 2: Wall-clock time overview (Beocat)
_Purpose: This figure compares multithreaded runtimes on Beocat using the same presentation as Figure 5._

```bash
python CODE_SupplFig1_WallclockTimeOverview_Beocat.py \
  --input-csv ./input_data/DATA_Benchmarking_on_Beocat__2026_11_20.csv \
  --output-prefix ./VIZ_SupplFig1_WallclockTimeOverview_Beocat/SupplFig1_WallclockTimeOverview_Beocat
```
![Beocat multithreading benchmarks](VIZ_SupplFig1_WallclockTimeOverview_Beocat/SupplFig1_WallclockTimeOverview_Beocat__2026_11_26.png)

---

### FUTURE Figure: Relative contributions of software and alignment multithreading to performance improvement
_Purpose: This figure shall demonstrate that simultaneous multithreading of both the general software workflow and the alignment software yields greater performance gains than multithreading either component individually._

```bash
python CODE-FUTURE_ParallelismTypes_Asteraceae_CDS.py \
  --input-csv ./input_data/DATA_ParallelismTypes_Asteraceae_CDS__2026_11_23.csv \
  --output-prefix ./VIZ-FUTURE_ParallelismTypes_Asteraceae_CDS/VIZ-FUTURE_ParallelismTypes_Asteraceae_CDS
```
![Visualization of parallelism types](VIZ-FUTURE_ParallelismTypes_Asteraceae_CDS/VIZ-FUTURE_ParallelismTypes_Asteraceae_CDS__2026_11_25.png)

---

### FUTURE Figure: Peak memory versus dataset size
_Purpose: This figure shall illustrate how peak memory usage varies with dataset size._

[View the figure (PDF)](VIZ-FUTURE_PeakMemory_vs_DatasetSize/VIZ-FUTURE_PeakMemory_vs_DatasetSize.pdf)

The code for generating this figure is not yet available.

---

### Table 1: Runtime through multithreading
_Purpose: This table compares runtime, speedup, and peak memory across datasets, marker types, and thread counts._

Table: [Markdown](TBL_Table1_Runtime_by_threads/TABLE_Runtime_by_threads.md) | [LaTeX](TBL_Table1_Runtime_by_threads/TABLE_Runtime_by_threads.tex)

```bash
python CODE_Table1_Runtime_by_threads.py \
  --input-csv ./input_data/DATA_Benchmarking_on_Workstation__2026_11_24.csv \
  --output-prefix ./TBL_Table1_Runtime_by_threads/TABLE_Runtime_by_threads
```
