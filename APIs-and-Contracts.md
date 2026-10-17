# APIs e contratos

As APIs do HelixForge definem papéis semânticos entre subworkflows. Providers
implementam esses papéis sem expor formatos específicos às etapas consumidoras.

| Domínio | APIs/providers principais |
|---|---|
| RNA-seq | QC; Reference Bundle; Alignment/STAR experimental; Quantification/Salmon; Import/tximport; DE/DESeq2; Gene Report |
| ChIP-seq | QC; Alignment/Bowtie2; BAM Processing; Peak Calling/MACS3; Peak QC/FRiP; Consensus ou IDR; Differential Binding; Annotation; Tracks; Report |
| Integrative | Integration API; Evidence Model; Harmonization; Molecular Integration; Regulatory Interpretation; Candidate Score; Statistics; Functional Analysis; Visualization; Report |

## Contrato comum de módulo

O primeiro elemento de dados é `meta`, com identidade estável. Cada processo
tem uma responsabilidade, entradas e saídas declaradas, recursos/labels,
ambiente reproduzível, versões, execução observável, stub e testes
proporcionais. Estados ausentes são honestos: uma API não fabrica zeros ou
artefatos para preencher informação indisponível.

```nextflow
tuple val(meta), path(primary_artifacts), emit: artifacts
tuple val(meta), path(report_artifacts),  emit: reports
tuple val(meta), path(version_file),      emit: versions
tuple val(meta), path(status_file),       emit: status
```

Muitas APIs separam contexto/validação, provider e agregação porque essas são
fronteiras reais de responsabilidade ou cache; processos vazios não são
criados apenas para satisfazer um desenho.

Referências: [contrato comum](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/module_contracts.md),
[API pública](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/public-api.md)
e [referência científica](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/science/scientific-reference.md).
