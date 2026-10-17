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
    CO -->|quando solicitado| DB["Differential Binding opcional"]
    IDR -->|quando solicitado| DB
    CO --> A["Annotation"]
    IDR --> A
    P --> T["Tracks"]
    A --> RP["Report"]
    T --> RP
    DB --> RP
    RP --> CM["chipseq_run_manifest.json"]
```

## Contratos científicos

- controles e réplicas são associados por IDs explícitos;
- índices Bowtie2 são pareados por chave de referência; bundles externos
  com manifesto válido são reutilizados sem reconstrução;
- trimming é opt-in, com qualidade/comprimento explícitos e módulos SE/PE
  compartilhados com RNA-seq, sem herdar silenciosamente sua política;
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

`full --chipseq_db_enabled false` completa anotação, tracks e relatório sem
inventar contrastes. `post_consensus` aceita inventário validado de consenso/IDR,
BAM/BAI, metadados e referência; não exige FASTQs nem reexecuta produtores.
`--chipseq_postprocess true` estende os modos `consensus` e `idr` até o relatório.

O contrato estável é `chipseq_run_manifest.json`, acompanhado por
`integration_artifacts/`. Consulte a [revisão científica](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/science/chipseq-scientific-review.md)
e as [APIs ChIP-seq](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/chipseq-api.md).
