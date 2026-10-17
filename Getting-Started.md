# Primeiros passos

## Ambiente certificado para a v1.2.0

- Linux x86_64; WSL2 é suportado para desenvolvimento;
- Java 21;
- Nextflow 25.10.7;
- Git;
- Docker para execução local containerizada, ou Slurm configurado pelo site.

Apptainer/Singularity e Conda estão declarados, mas permanecem experimentais.
Execução nativa no Windows não é suportada.

```bash
git clone https://github.com/GMiguelAlves/HelixForge.git
cd HelixForge
git checkout v1.2.0
curl -fsSL https://get.nextflow.io | NXF_VER=25.10.7 bash
chmod +x nextflow
NEXTFLOW="$PWD/nextflow" bin/helixforge-doctor
```

## Primeiro smoke test

Este comando compõe os quatro workflows e produz contratos simulados. Ele não
executa ferramentas científicas nem valida resultados biológicos.

```bash
./nextflow run . -profile test -stub-run \
  --workflow all \
  --outdir results/quickstart
```

## Exemplo Integrative reduzido e real

O fixture é sintético, determinístico e não contém dados privados.

```bash
python3 tests/integrative_workflow/prepare_fixture.py \
  --output /tmp/helixforge-integrative-fixture

./nextflow run tests/integrative_workflow/main.nf \
  -c tests/integrative_workflow/nextflow.config \
  --rna_manifest /tmp/helixforge-integrative-fixture/rna/rnaseq_run_manifest.json \
  --chip_manifest /tmp/helixforge-integrative-fixture/chip/chipseq_run_manifest.json \
  --outdir results/integrative-example
```

Antes de dados reais, leia [Workflows e modos](Workflow-Modes), prepare
FASTQs/referências localmente e versione as especificações científicas. O
HelixForge não baixa dados dentro do DAG científico.
