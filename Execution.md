# Execução

## Matriz de suporte da v1.0.0

| Perfil/runtime | Estado |
|---|---|
| `test` | fixtures determinísticos e recursos conservadores |
| `local` | suportado quando as ferramentas requeridas estão disponíveis |
| `docker` | suportado e recomendado localmente |
| `slurm` | suportado com configuração específica do site |
| `apptainer` / `singularity` | experimental |
| `conda` | experimental |

A base certificada é Nextflow 25.10.7 com Java 21 em Linux x86_64. No cluster
de validação, não havia runtime Apptainer administrativamente suportado nos
head/compute nodes com acesso simultâneo a GHCR, Quay e mounts necessários;
isso é uma limitação operacional externa, não uma falha científica.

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

`-resume` depende conjuntamente do banco de tarefas e do mesmo `work/`. Uma
combinação de filesystem compartilhado/WSL testada persistiu LevelDB sem
entradas de tarefa, impedindo cache elegível; confirme o comportamento no site
antes de depender de invalidação seletiva.

Cada run produz `trace.txt`, `timeline.html`, `report.html` e `dag.html`. Esses
arquivos descrevem a execução; os manifests terminais descrevem o significado
científico.

Detalhes: [instalação](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/installation.md)
e [limitações](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/limitations.md).
