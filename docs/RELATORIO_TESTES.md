# Relatório de Validação Cruzada – Etapa 2

Segurança da Informação – IFAM

## 1. Identificação

- **Grupo avaliador:** Grupo 12
- **Integrantes:** Davi Camargo e Ester Lohana
- **Grupo avaliado:** Grupo 02
- **Repositório avaliado:** https://github.com/vitopsss/seguranca-trabalho-etapa1
- **Tag avaliada:** `v1.0-entrega`
- **Commit avaliado:** `6541ab9dc8924fe3effb61f2a1aff49848f5bac5`
- **Data da execução:** 03/12/2026

O objetivo da avaliação foi verificar o atendimento aos requisitos de integridade de arquivos com SHA-256, assinatura digital Ed25519 e interoperabilidade entre as ferramentas dos dois grupos. Foi utilizada a versão entregue na Etapa 1, sem alterações no código-fonte avaliado.

## 2. Ambiente de testes

| Componente | Versão ou descrição |
|---|---|
| Sistema operacional | Windows 11 Pro (10.0.26200) |
| Terminal e editor | PowerShell integrado ao VS Code |
| Python | 3.13.17 |
| cryptography | 50.0.2 |
| cffi | 2.1.1 |
| pycparser | 3.12 |
| Referência independente de SHA-256 | Get-FileHash (PowerShell) |

O repositório foi clonado e a tag `v1.0-entrega` selecionada. As dependências foram instaladas em um ambiente virtual criado com `python -m venv .venv`, conforme o README. A política de execução do PowerShell bloqueou a ativação pelo script `Activate.ps1`. Foi utilizado o procedimento alternativo documentado pelo grupo avaliado: execução direta de `.\.venv\Scripts\python.exe`, sem alteração da política de segurança.

Os testes foram realizados com arquivos fictícios e chaves geradas exclusivamente para a avaliação. Ao final, `git status` confirmou que o repositório avaliado permanecia na tag indicada e sem alterações rastreadas ou arquivos não rastreados reportados pelo Git.

## 3. Resultados dos testes

AP = aprovado; RE = reprovado; BL = bloqueado.

| Teste | Estado | Resultado observado e evidência |
|---|---|---|
| T01 – Instalação e execução | AP | Dependências instaladas e comando `--help` executado conforme o README. [Registro T01](evidencias/etapa2/T01_instalacao.txt). |
| T02 – SHA-256 | AP | Hash calculado pela ferramenta correspondeu ao resultado independente de `Get-FileHash`. [Registro](evidencias/etapa2/execucao_testes.txt) e [documento](evidencias/etapa2/documento.txt). |
| T03 – Alteração do arquivo | AP | O comando `check` identificou a divergência e retornou código 1. [Registro](evidencias/etapa2/execucao_testes.txt) e [arquivo alterado](evidencias/etapa2/documento_alterado.txt). |
| T04 – Geração de chaves | AP | Chaves PEM geradas com sucesso (código 0), com cabeçalhos esperados e tipos Ed25519PrivateKey e Ed25519PublicKey reconhecidos pela biblioteca. [Registro](evidencias/etapa2/execucao_testes.txt) e [chave pública](evidencias/etapa2/chave_publica.pem). |
| T05 – Assinatura e verificação | AP | Assinatura binária de 64 bytes gerada e validada; ambos os comandos retornaram 0. [Registro](evidencias/etapa2/execucao_testes.txt) e [assinatura](evidencias/etapa2/assinatura.sig). |
| T06 – Arquivo alterado após assinatura | AP | A assinatura original foi rejeitada para a cópia modificada (código 1). [Registro](evidencias/etapa2/execucao_testes.txt) e [arquivo modificado](evidencias/etapa2/documento_t06.txt). |
| T07 – Chave pública incorreta | AP | A assinatura foi rejeitada com uma chave pública de outro par (código 1). [Registro](evidencias/etapa2/execucao_testes.txt) e [segunda chave pública](evidencias/etapa2/chave_publica_t07.pem). |
| T08 – Interoperabilidade | AP | Assinatura de 64 bytes produzida pelo CrypSafe e validada pelas duas ferramentas (código 0). [Registro](evidencias/etapa2/execucao_testes.txt), [assinatura](evidencias/etapa2/assinatura_t08.sig) e [chave pública](evidencias/etapa2/publica_t08.pem). |

**Total:** 8 aprovados, 0 reprovados e 0 bloqueados.

### 3.1. Teste de integridade (T02 e T03)

O arquivo `exemplos/documento.txt` apresentou o seguinte SHA-256 tanto na ferramenta avaliada quanto no PowerShell (desconsiderando maiúsculas e minúsculas):

```text
391ee62ff3bb353a88b0c3aefa0d9cb9d58c7b5068ff05f8373fff14bd62b73d
```

Após a alteração de uma cópia, o hash passou a ser:

```text
cd1fcddada409314b18183f78ed9ba4c5c13ff9c7ab803a43fd7169d81332def
```

O comando `check` detectou a diferença e retornou código 1, demonstrando o funcionamento esperado da verificação de integridade.

### 3.2. Teste de interoperabilidade (T08)

Foi utilizada a ferramenta CrypSafe do Grupo 12, na tag `v1.0-entrega`, commit `1c3c5ec`, executada com o Python e a biblioteca cryptography do ambiente virtual da ferramenta avaliada. O CrypSafe gerou um novo par de chaves Ed25519 e assinou o mesmo documento original utilizado nos demais testes. A assinatura gerada possuía 64 bytes. O CrypSafe verificou a própria assinatura com sucesso e, em seguida, a ferramenta do Grupo 02 também retornou `ASSINATURA VÁLIDA`, com código de saída 0, utilizando o mesmo documento, a chave pública correspondente e a assinatura original. Não houve conversão dos formatos nem alteração dos artefatos entre as ferramentas.

Os registros e os artefatos públicos utilizados estão disponíveis em [evidencias/etapa2](evidencias/etapa2/). As chaves privadas não foram incluídas nas evidências publicadas.

## 4. Não conformidades

Não foram observadas não conformidades nos testes executados. O bloqueio da ativação do ambiente virtual foi causado pela política de execução do PowerShell e contornado pelo procedimento já previsto no README, portanto não foi classificado como falha da ferramenta.

A mensagem adicional de comando não reconhecido registrada após o T07 ocorreu pela inserção acidental da saída esperada no terminal, após a obtenção do resultado correto. Não corresponde a uma falha da implementação avaliada.

## 5. Conclusão técnica

A ferramenta do Grupo 02 atendeu aos requisitos verificados nos oito testes obrigatórios. O cálculo de SHA-256 correspondeu à referência independente, as alterações nos arquivos foram detectadas e as assinaturas digitais foram corretamente aceitas ou rejeitadas conforme os documentos e as chaves utilizados.

O teste de interoperabilidade confirmou que a ferramenta avaliada consegue verificar uma assinatura Ed25519 produzida pelo CrypSafe. Não foram identificados problemas ou limitações funcionais nos cenários testados. A avaliação se restringe à versão indicada, ao ambiente registrado e aos oito procedimentos obrigatórios; não constitui uma auditoria completa de segurança.

**Classificação final: Conforme**, pois todos os testes obrigatórios foram aprovados, sem reprovações ou bloqueios.

**Comunicação via GitHub:** [Issue de validação cruzada #1](https://github.com/vitopsss/seguranca-trabalho-etapa1/issues/1).
