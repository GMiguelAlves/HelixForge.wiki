# Migração para v1 e legado

A migração nativa foi concluída para os três workflows. A árvore ativa não
contém coordenadores executáveis nem fallbacks legados. Implementações
históricas permanecem disponíveis somente em tags imutáveis:

- `rnaseq-legacy-v1.0.0`;
- `chipseq-legacy-v1.0.0`;
- `integrative-legacy-v1.0.0`.

Essas tags são referências de auditoria e regressão, não caminhos suportados
no workflow atual. Fixtures e produtos golden revisados podem permanecer na
árvore como oráculos de regressão sem reintroduzir os coordenadores antigos.

## Mudanças de uso relevantes

- dados devem existir localmente; download saiu do DAG científico;
- Salmon é o caminho RNA-seq de produção, STAR é experimental;
- Import e designs/contrasts estatísticos são políticas explícitas;
- batch entra no modelo, não em uma correção automática da matriz inferencial;
- `chipseq_run_mode=full` é totalmente nativo e IDR é opcional;
- Integrative consome manifests terminais e policies versionadas, não
  diretórios arbitrários do legado;
- consumers usam papéis semânticos dos manifests, não nomes internos de paths.

Consulte [Migrating to v1](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/migrating-to-v1.md),
o [relatório de validação final](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/validation/final-validation-report.md)
e as [limitações](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/guides/limitations.md).
