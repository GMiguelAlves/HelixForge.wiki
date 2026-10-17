# Execução

## Matriz de suporte da v1.2.0

| Perfil/runtime | Estado |
|---|---|
| `test` | fixtures determinísticos e recursos conservadores |
| `local` | suportado quando as ferramentas requeridas estão disponíveis |
| `docker` | suportado e recomendado localmente |
| `slurm` | suportado com configuração específica do site |
| `apptainer` / `singularity` | experimental |
| `conda` | experimental |

A base certificada é Nextflow 25.10.7 com Java 21 em Linux x86_64, usando o
launcher oficial. Para Apptainer, valide runtime, registries e mounts no site.
Execução reduzida com ambientes Conda existentes não certifica a recriação
automática de todos os ambientes pelo perfil `conda`.

## Exemplos

```bash
# RNA-seq de produção
nextflow run . -profile docker \
  --workflow rnaseq --rnaseq_run_mode full \
  --rnaseq_config /path/pipeline_config.sh \
  --rnaseq_de_spec /path/de_spec.json \
  --outdir results

# ChIP-seq de produção
nextflow run . -profile docker \
  --workflow chipseq --chipseq_run_mode full \
  --chipseq_config /path/pipeline_config.sh \
  --chipseq_db_spec /path/differential_binding.json \
  --outdir results
```

No Slurm, forneça a configuração do site com `-c`. Não execute processamento
científico no head node: Nextflow submete cada processo e nenhum módulo chama
`sbatch` ou `srun` internamente.

## Cache e artefatos operacionais

`-resume` depende do banco de tarefas e dos outputs preservados em `work/`.
Use o launcher oficial: invocar diretamente `java -jar` não é suportado.
O antigo problema de persistência foi resolvido pela correção desse launcher,
não permanece uma limitação atribuída ao filesystem ou ao Nextflow.

Inputs, parâmetros e scripts alterados invalidam as tarefas afetadas; resultados
com conteúdo inalterado podem preservar os descendentes em cache. Uma repetição
idêntica pode atualizar apenas o manifesto terminal para registrar o novo nome
da execução, sem repetir análise científica.

Em `<outdir>/pipeline_info/`, os nomes padrão são `execution_trace.tsv`,
`execution_timeline.html`, `execution_report.html` e `pipeline_dag.html`.
Configurações de teste podem desabilitar esses relatórios ou sobrescrever nomes.

Detalhes: [instalação](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/installation.md)
e [limitações](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/limitations.md).
