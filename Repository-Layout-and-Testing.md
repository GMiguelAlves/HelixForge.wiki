# Estrutura do repositório e testes

```text
HelixForge/
├── main.nf
├── nextflow.config
├── nextflow_schema.json
├── workflows/
├── subworkflows/local/
├── modules/local/
├── conf/ e profiles/
├── assets/ e schemas/
├── tests/
├── docs/
├── containers/
└── bin/
```

A Wiki é um repositório Git separado; `docs/` é a fonte técnica versionada de
verdade. Paths de `work/`, nomes internos de processos e layout intermediário
não fazem parte da API pública.

## Estratégia de testes

- unit/contract: testes Python sob `tests/`;
- stub: composição dos workflows e módulos sem ferramentas científicas;
- funcional: providers reais sobre dados reduzidos e determinísticos;
- regressão: comparação byte-exact ou semântica conforme o artefato;
- operacional: containers, Slurm, cache/resume e clone limpo.

```bash
python3 -m pip install -r requirements-dev.txt
python3 tests/run_unit_tests.py
nextflow lint .
```

O runner central evita o falso positivo de uma descoberta que executa zero
testes. Fixtures devem ser sintéticos ou redistribuíveis, pequenos,
reproduzíveis e documentados. Testes sintéticos validam software, contratos e
determinismo; não substituem benchmark biológico.

Veja o [guia do desenvolvedor](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/developer-guide.md)
e os [registros históricos de validação](https://github.com/GMiguelAlves/HelixForge/blob/master/docs/index.md#historical-and-validation-records).
