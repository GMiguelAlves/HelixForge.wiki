# Visão geral da arquitetura

O HelixForge separa orquestração, contratos científicos e providers. Workflows
trocam canais tipados e manifests versionados; consumidores selecionam
artefatos pelo papel semântico, não pela posição no canal ou por busca em
diretórios.

```mermaid
flowchart TD
    W["Workflow"] --> S["Subworkflow"]
    S --> A["API / contrato"]
    A --> P["Provider"]
    P --> T["Ferramenta"]
    T --> O["Artefatos semânticos"]
    O --> M["Manifest + proveniência"]
```

| Camada | Responsabilidade |
|---|---|
| Workflow | Selecionar modo e coordenar os grandes ramos. |
| Subworkflow | Compor processos e fronteiras reais de cache. |
| API | Definir identidade, entradas, estados e saídas semânticas. |
| Provider | Implementar uma API com ferramenta ou estratégia concreta. |
| Processo | Executar uma responsabilidade com recursos e ambiente declarados. |
| Manifest | Descrever artefatos, identidade, estado e lineage. |

## Composição de topo

RNA-seq e ChIP-seq podem executar independentemente. O workflow `all` passa
seus bundles terminais reais para o Integrative; não usa tokens de conclusão
como dados. O Integrative normaliza evidências, harmoniza identidades, produz
uma tabela molecular conjunta, interpreta padrões regulatórios, prioriza
candidatos e gera relatório e manifest terminal.

## Execução

Nextflow é o único responsável pelo agendamento local ou Slurm. Módulos não
submetem `sbatch` ou `srun`. CPUs, memória, tempo, fila, containers e ambientes
são preocupações de execução; parâmetros científicos permanecem explícitos e
versionáveis.

Detalhes: [arquitetura técnica](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/architecture/architecture.md),
[API pública](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/public-api.md)
e [contrato de módulos](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/module_contracts.md).
