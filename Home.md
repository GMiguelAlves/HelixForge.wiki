# HelixForge

HelixForge é um framework reprodutível em Nextflow DSL2 para RNA-seq,
ChIP-seq e integração de evidências moleculares entre ensaios. A versão estável
`v1.2.0` reúne workflows nativos, contratos científicos explícitos,
proveniência e saídas determinísticas. A classificação global dos benchmarks
congelados é `PASS_WITH_LIMITATIONS`.

## Workflows públicos

| Workflow | Caminho principal | Contrato terminal |
|---|---|---|
| RNA-seq | QC → Salmon → tximport → DESeq2 → relatórios | `rnaseq_run_manifest.json` |
| ChIP-seq | QC/trimming opcional → Bowtie2 → BAM processing → MACS3 → QC/consenso ou IDR → binding diferencial opcional → anotação/tracks → relatório | `chipseq_run_manifest.json` |
| Integrative | manifests RNA/ChIP → harmonização → integração → priorização → interpretação funcional → relatório | `integrative_run_manifest.json` |
| All | RNA-seq e ChIP-seq independentes, seguidos por Integrative | os três manifests |

```mermaid
flowchart TB
    MAIN["main.nf"] --> RNA["RNA-seq"]
    MAIN --> CHIP["ChIP-seq"]
    MAIN --> INT["Integrative"]
    MAIN --> ALL["all"]
    ALL --> RNA
    ALL --> CHIP
    RNA --> RM["RNA terminal manifest"]
    CHIP --> CM["ChIP terminal manifest"]
    RM --> INT
    CM --> INT
    INT --> IM["Integrative terminal manifest"]
```

Salmon é o provider RNA-seq certificado para produção. STAR implementa a
Alignment API, mas permanece experimental e nunca é selecionado implicitamente.
IDR é um ramo ChIP-seq opcional para exatamente duas réplicas biológicas
compatíveis.

Na v1.2.0, índices Bowtie2 podem ser reutilizados por manifesto, trimming
ChIP-seq é opt-in e `post_consensus` permite continuar de artefatos aceitos
sem repetir processamento upstream. Os benchmarks congelados não foram
reexecutados nem tiveram seus critérios alterados por esta release.

- [Notas v1.2.0](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/releases/release-notes-v1.2.0.md)
- [Notas v1.1.0](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/releases/release-notes-v1.1.0.md)

## Comece aqui

- [Primeiros passos](Getting-Started)
- [Arquitetura](Architecture-Overview)
- [Workflows e modos](Workflow-Modes)
- [RNA-seq](RNA-seq), [ChIP-seq](ChIP-seq) e [Integrative](Integrative)
- [Execução](Execution)
- [Manifests e proveniência](Manifests-and-Provenance)
- [Migração para v1 e legado](Migration-and-Legacy)

O repositório é a fonte versionada de verdade. Consulte também o
[índice completo da documentação](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/index.md),
as [limitações atuais](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/limitations.md)
e o [roadmap científico](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/roadmap.md).
