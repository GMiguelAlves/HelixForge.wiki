# Manifests e proveniência

Um caminho diz onde um arquivo está; um manifest declara o que ele representa,
a qual entidade pertence, seu estado, checksum e relações upstream. Isso evita
joins por posição, globs e convenções ocultas de diretório.

## Fronteira estável

```text
<outdir>/rnaseq/rnaseq_run_manifest.json
<outdir>/chipseq/chipseq_run_manifest.json
<outdir>/integration/integrative_run_manifest.json
```

RNA e ChIP publicam também `integration_artifacts/`, contendo apenas os
produtos elegíveis à integração. O Integrative consome exatamente um manifest
de cada ensaio, valida schema, identidade, referência, checksums e caminhos
visíveis e produz seu próprio contrato terminal.

O envelope comum inclui `schema_version`, `type`, `id` estável e `status`.
Campos de domínio preservam amostra, record, dataset, condição, target,
réplicas, referência, parâmetros e artefatos quando aplicáveis. Ausência de um
valor científico nunca é convertida em zero.

## Proveniência

Conforme o módulo, manifest, `versions.yml`, execution metadata e logs registram
provider/versão, comando, parâmetros, recursos, checksums e o checksum do
manifest upstream. Os manifests terminais referenciam artefatos conhecidos por
canais; não são montados por varredura do diretório de resultados.

## Comparação reprodutível

| Classe | Exemplos | Regra |
|---|---|---|
| Byte-exact | FASTQ, BAM/BAI, referências fixas | checksum criptográfico |
| Semântica | JSON, TSV, matrizes e estatísticas | schema, IDs, valores e tolerância documentada |
| Apresentação | HTML e gráficos | seções, artefatos e valores científicos; bytes podem variar |

Veja os [contratos terminais](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/api/terminal_manifests.md)
e o [guia de outputs](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/outputs.md).
