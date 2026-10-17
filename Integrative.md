# Integrative

O workflow Integrative combina evidência semântica de execuções RNA-seq e
ChIP-seq concluídas. Ele é nativo e não lê diretórios legados arbitrários.

```mermaid
flowchart TD
    RM["RNA terminal manifest"] --> RV["RNA evidence provider"]
    CM["ChIP terminal manifest"] --> CV["ChIP evidence provider"]
    RV --> H["Harmonização cross-assay"]
    CV --> H
    H --> M["Integração de evidência molecular"]
    M --> I["Interpretação regulatória"]
    I --> S["Candidate Score v1"]
    S --> ST["Estatísticas cross-assay"]
    ST --> F["Análise funcional"]
    F --> V["Visualizações"]
    V --> R["Relatório self-contained"]
    R --> IM["integrative_run_manifest.json"]
```

## Entradas

- `--rna_manifest` e seu `integration_artifacts/` irmão;
- `--chip_manifest` e seu `integration_artifacts/` irmão;
- policies versionadas de harmonização, papéis das marcas, interpretação,
  contexto de priorização e anotação funcional.

O preflight rejeita contratos terminais inválidos, referências incompatíveis,
identidades ambíguas e checksums incorretos antes de integrar. Providers
independentes normalizam cada ensaio no Evidence Model; a integração preserva
ausências e usa full outer joins quando necessário.

Candidate Score v1 e seus desempates são determinísticos e versionados. A
análise funcional usa universo declarado, Fisher unilateral e ajuste
Benjamini–Hochberg. O resultado é evidência de interpretação, não prova de
mecanismo biológico.

Saídas principais incluem `candidate_ranking.tsv`, tabelas funcionais,
visualizações, relatório HTML e `integrative_run_manifest.json`.

Referências: [Integration API](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/integration_api.md),
[Evidence Model](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/evidence_model.md),
[integração cross-assay](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/science/cross_assay_integration.md)
e [interpretação regulatória](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/science/regulatory_interpretation.md).
