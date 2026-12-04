# Arquitetura do Youkai

Versão 4.0.5

O Youkai é organizado em módulos para separar as interações com o Discord das operações de publicação, exportação, atendimento e armazenamento.

## Visão geral

```mermaid
flowchart TD
    A[Usuário no Discord] --> B[Comandos e interfaces]
    B --> C[Orquestração]
    C --> D[Publicação de mídias]
    C --> E[Transcrição e exportação]
    C --> F[Atendimento e configurações]
    D --> G[Processamento de mídias]
    E --> G
    E --> H[HTML e ZIP]
    F --> I[(SQLite)]
    C -.-> J[Monitoramento de recursos]
```

## Componentes

| Componente | Responsabilidade |
| --- | --- |
| Interfaces | Comandos, painéis e interações no Discord |
| Publicação | Preparação de conteúdo, prévias e envio de arquivos |
| Exportação | Geração de HTML, organização de anexos e pacotes ZIP |
| Persistência | Configuração por servidor e migração do banco SQLite |
| Monitoramento | Acompanhamento de memória, CPU e espaço temporário |
| Segurança | Controle de acesso e tratamento de informações sensíveis |

## Decisões técnicas

- Operações assíncronas para lidar com entrada e saída de dados.
- Separação das tarefas de processamento selecionadas do fluxo principal.
- SQLite para armazenamento persistente de configurações.
- SHA-256 para verificação de integridade dos arquivos exportados.

O diagrama apresenta a divisão funcional do sistema em operação. Os detalhes internos da implantação são mantidos fora da documentação pública.
