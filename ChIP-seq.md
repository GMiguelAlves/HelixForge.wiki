# ChIP-seq

`chipseq_run_mode=full` coordena todo o caminho nativo em uma única sessão
Nextflow. Não existe fallback legado no workflow ativo.

```mermaid
flowchart TD
    M["Metadata e controles"] --> Q["FastQC + MultiQC"]
    R["Referência"] --> B["Bowtie2 index + alignment"]
    Q --> B
    B --> P["BAM processing"]
    P --> C["MACS3 Peak Calling"]
    C --> F["FRiP / Peak QC"]
    F --> S{"Peak set"}
    S -->|consensus| CO["Consensus"]
    S -->|opcional| IDR["IDR 2.0.4.2"]
    CO --> DB["Differential Binding"]
    IDR --> DB
    DB --> A["Annotation"]
    P --> T["Tracks"]
    A --> RP["Report"]
    T --> RP
    RP --> CM["chipseq_run_manifest.json"]
```

## Contratos científicos

- controles e réplicas são associados por IDs explícitos;
- índices Bowtie2 são pareados por chave de referência;
- seleção, duplicatas, blacklist e métricas do BAM são responsabilidades
  independentes e rastreáveis;
- MACS3 recebe tipo de pico, tamanho efetivo do genoma e cutoffs explícitos;
- FRiP não altera o peak set;
- consensus suporta union, intersection e replicate support;
- IDR exige exatamente duas réplicas biológicas narrowPeak compatíveis,
  premerged, com threshold e métrica de ranking explícitos;
- Differential Binding usa featureCounts e modelo DESeq2/contrasts explícitos;
- annotation, tracks e report agregam entradas declaradas, sem buscar arquivos
  em diretórios.

O contrato estável é `chipseq_run_manifest.json`, acompanhado por
`integration_artifacts/`. Consulte a [revisão científica](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/chipseq-scientific-review.md)
e as [APIs ChIP-seq](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/chipseq-api.md).
