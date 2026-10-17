# RNA-seq

O caminho de produção transforma FASTQs locais validados em quantificação,
matrizes gene-level, expressão diferencial e relatórios. Download não faz
parte do DAG científico.

```mermaid
flowchart TD
    C["Config/contexto"] --> M["Metadata nativa"]
    M --> R["Reference Bundle"]
    M --> Q["QC nativo"]
    Q --> S["Salmon index + quant"]
    Q -. "seleção explícita" .-> STAR["STAR experimental"]
    S --> I["Import API / tximport"]
    STAR --> I
    I --> D["DESeq2: preflight → modelo → contrasts"]
    D --> G["Gene Report"]
    G --> RM["rnaseq_run_manifest.json"]
```

## Políticas principais

- FastQC, Trim Galore, merge e MultiQC são módulos nativos e reutilizáveis.
- Metadata e Reference Bundle são nativos; um pequeno adapter apenas traduz a
  configuração shell existente.
- Salmon 1.10.3 é o quantificador certificado para produção.
- `SALMON_INDEX` e `SALMON_QUANT` têm fronteiras de cache independentes.
- Um índice Salmon externo com manifesto válido passa por
  `SALMON_INDEX_VALIDATE`, sem reconstrução e sem depender de `-resume`.
- Single-end Salmon é suportado com R1, layout explícito e distribuição de
  fragmentos justificada. O caminho reduzido sintético passou; cada estudo
  biológico requer sua própria revisão. Não misture layouts no mesmo dataset.
- Import consome manifests e canais. Para Salmon, `TX2GENE_BUILD` é separado de
  `TXIMPORT`; a política explicita `countsFromAbundance`, normalização de IDs,
  `ignoreTxVersion` e `ignoreAfterBar`.
- Batch entra em uma fórmula estimável, por exemplo `~ batch + condition`.
  Matrizes corrigidas são exploratórias e não alimentam DESeq2 automaticamente.
- O relatório de genes candidatos agrega produtos existentes sem alterar a
  inferência. Enriquecimento GO/KEGG/Reactome permanece no roadmap.
- `report_reentry` recria o relatório usando artefatos Import/DE preservados,
  sem exigir FASTQs, cache ou workdir originais.

O contrato estável é `rnaseq_run_manifest.json`, acompanhado por
`integration_artifacts/`. Consulte a [política de importação](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/science/rnaseq_import_policy.md),
a [Differential Expression API](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/differential_expression_api.md)
e a [Report API](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/rnaseq_report_api.md).
