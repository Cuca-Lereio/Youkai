# Arquitetura do Youkai — visão geral

Referência: código-fonte da versão 4.0.5.

## Componentes

```mermaid
flowchart TD
    A[Usuário no Discord] --> B[Integração e interfaces]
    B --> C[Orquestração de operações]
    C --> D[Publicação de mídias]
    C --> E[Exportação e arquivamento]
    C --> F[Atendimento e configurações]
    D --> G[Processamento e validação de mídias]
    E --> G
    E --> H[HTML e pacotes ZIP]
    F --> I[(SQLite)]
    C -. monitoramento .-> J[Monitor de recursos]
```

Diagrama conceitual das responsabilidades; não representa uma topologia de implantação nem expõe detalhes internos de autorização.

## Responsabilidades

- **Integração e interfaces:** comandos, painéis e interações com o Discord.
- **Publicação:** preparação de conteúdo, prévias e transferência de arquivos.
- **Exportação:** geração de HTML, organização de anexos e criação de pacotes ZIP.
- **Persistência:** configuração por servidor, migração de dados e armazenamento SQLite.
- **Monitoramento:** acompanhamento de memória, CPU, espaço temporário e continuidade de operações.
- **Segurança:** validação de acessos, tratamento de credenciais e redução de informações sensíveis em logs.

## Decisões de projeto

A divisão em módulos facilita a manutenção e a separação das responsabilidades. Operações assíncronas e execução de tarefas selecionadas fora do fluxo principal ajudam a organizar trabalhos de entrada e saída e processamento de arquivos.

Os arquivos exportados incluem mecanismos de verificação de integridade. O armazenamento persistente utiliza SQLite e possui suporte a migração de esquema.

## Limitações

Esta é uma descrição baseada em inspeção estática do código. Não foram medidos desempenho, disponibilidade, capacidade de atendimento ou segurança em produção. Não há afirmação de microserviços independentes ou de distribuição entre servidores físicos.
