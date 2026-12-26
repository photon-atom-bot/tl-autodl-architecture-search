# AutoDL Architecture Search — consumidor

Este repositório chama um único validator do suite reutilizável de Transfer-Learning.

- **Validator ID:** `tl-autodl-architecture-search`
- **Fonte:** `Transfer-Learning/python/autodl/architecture_search.py`
- **SHA do código-fonte revisado:** `400dfc0533c7026a6927762a875cdf8aa2b67516`
- **Verificação:** `python -m py_compile` no arquivo upstream. É uma checagem estática de sintaxe/bytecode; não executa busca de arquiteturas nem treinamento.

O caller é manual para evitar uma execução antes da publicação do novo reusable workflow em `.github/workflows/transfer-learning-validation-suite.yml` no proprietário. A referência `@main` é provisória; substituí-la pelo SHA imutável do commit do proprietário que contém o suite antes de despachar a validação.
