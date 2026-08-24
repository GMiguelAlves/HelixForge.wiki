# Workflows e modos

O ponto de entrada público é `--workflow rnaseq|chipseq|integrative|all`.

## RNA-seq

| Modo | Resultado |
|---|---|
| `qc` | FastQC, Trim Galore, merge e MultiQC |
| `alignment` | provider STAR experimental |
| `quant` / `quantification` | índice e quantificação Salmon |
| `import` | matrizes gene-level pela Import API |
| `de` / `differential_expression` | modelo e contrasts DESeq2 |
| `report` | relatório nativo de genes candidatos |
| `full` | caminho de produção completo e manifest terminal |

Salmon é o caminho de produção. STAR só é executado por seleção explícita.
`rnaseq_analysis_mode=both` permite o fan-out independente; a Import API usa o
provider declarado, sem inferi-lo pelo nome dos arquivos.

## ChIP-seq

| Modo | Resultado |
|---|---|
| `qc` | metadata, FastQC e MultiQC |
| `alignment` | índice e alinhamento Bowtie2 |
| `post_alignment` | seleção, duplicatas, blacklist e BAM final |
| `peaks` | Peak Calling por MACS3 |
| `peak_qc` | FRiP e estatísticas |
| `consensus` | union, intersection ou replicate support |
| `idr` | IDR 2.0.4.2 para duas réplicas compatíveis |
| `differential_binding` | featureCounts + DESeq2 |
| `annotation` | associação pico–feature/gene |
| `tracks` | BigWig e agregações declaradas |
| `report` | relatório HTML self-contained |
| `full` | todos os estágios nativos, com IDR opcional |

Os modos standalone `annotation`, `tracks` e `report` consomem inventários
explícitos e não redescobrem nem reexecutam produtores upstream.

## Integrative e all

`integrative` consome `--rna_manifest` e `--chip_manifest`, seus bundles
`integration_artifacts/` e políticas versionadas. `all` inicia os dois ensaios
independentemente e encaminha seus contratos terminais ao Integrative.

Veja os inputs e exemplos no [guia de workflows](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/workflows.md)
e os tipos/defaults em [`nextflow_schema.json`](https://github.com/GMiguelAlves/HelixForge/blob/master/nextflow_schema.json).
