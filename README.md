# Youkai

![Status: em operação](https://img.shields.io/badge/status-em%20opera%C3%A7%C3%A3o-brightgreen)

Bot desenvolvido para automatizar tarefas e facilitar a administração da comunidade ZZZBR no Discord. O projeto está em operação e recebe atualizações conforme as necessidades da equipe.

**Versão documentada:** 4.0.5

## Funcionalidades

- Publicação de mídias com prévia e personalização do conteúdo.
- Transcrição de canais e exportação de históricos em HTML e ZIP.
- Arquivamento de mídias e anexos.
- Atendimento privado e organização de registros de moderação.
- Configurações persistentes e controle de acesso por servidor.
- Monitoramento do consumo de recursos durante o processamento de arquivos.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Python | Lógica e organização dos módulos |
| discord.py | Integração com o Discord |
| asyncio e aiohttp | Operações assíncronas e transferências HTTP |
| SQLite | Persistência e migração de dados |
| HTML, CSS e SVG | Interface das transcrições exportadas |
| ZIP e SHA-256 | Empacotamento e verificação de integridade |
| Linux e cgroups | Monitoramento de recursos |

## Arquitetura

O sistema é dividido em módulos responsáveis pelas interfaces do Discord, publicação, transcrição, atendimento, persistência e monitoramento. Essa separação facilita a manutenção e a evolução das funcionalidades.

[Documentação da arquitetura](docs/arquitetura.md)

## Segurança e privacidade

As credenciais são gerenciadas por variáveis de ambiente. O sistema utiliza controles de acesso, filtragem de dados sensíveis em logs e verificações de integridade dos arquivos.

Este repositório reúne a documentação pública do projeto. O código operacional e os dados da comunidade permanecem privados.

## Desenvolvimento

As funcionalidades são testadas durante o desenvolvimento e utilizadas no dia a dia da comunidade. O projeto segue em evolução, com foco na estabilidade e na eficiência das operações.

**Desenvolvimento:** [Revyd Ribeiro Oliveira](https://github.com/Cuca-Lereio)
