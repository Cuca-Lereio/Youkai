# Youkai

**Automação, gerenciamento de comunidades e processamento de mídias no Discord**

Youkai é um sistema de software em operação, desenvolvido para atender às necessidades reais da comunidade ZZZBR no Discord. A versão apresentada neste portfólio é a **4.0.5**.

![Status](https://img.shields.io/badge/status-em%20opera%C3%A7%C3%A3o-brightgreen)

O sistema foi desenvolvido com foco em automação de processos, organização de informações, experiência do usuário e manutenção de recursos operacionais.

## Funcionalidades

- Central de publicação de mídias com prévia e personalização de conteúdo.
- Exportação de históricos de canais em HTML e pacotes ZIP.
- Arquivamento de anexos, mídias e informações de transcrições.
- Fluxos de atendimento privado e organização de registros administrativos.
- Configurações persistentes e gerenciamento de acesso por servidor.
- Monitoramento de recursos para operações de processamento de arquivos.

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| Python | Lógica do sistema e organização modular |
| discord.py | Integração com a API do Discord e interfaces de interação |
| asyncio | Operações assíncronas |
| aiohttp | Transferência de mídias via HTTP |
| SQLite | Persistência de configurações e dados operacionais |
| HTML, CSS e SVG | Interface dos arquivos exportados |
| ZIP e SHA-256 | Empacotamento e verificação de integridade |
| Linux / cgroups | Monitoramento de recursos |

## Arquitetura

A versão 4.0.5 contém 30 arquivos Python, além de recursos visuais e configuração de implantação. A organização separa integração com o Discord, interfaces, publicação, persistência, exportação, gerenciamento de mídias e monitoramento.

Consulte a [visão geral da arquitetura](docs/arquitetura.md).

## Segurança e privacidade

O código utiliza variáveis de ambiente para credenciais, filtragem de informações sensíveis em logs, mecanismos de controle de acesso e verificações de integridade de arquivos. Esses mecanismos não constituem garantia de segurança absoluta.

Este repositório público tem finalidade de portfólio e apresenta documentação técnica. O código operacional completo, os detalhes internos de autorização, as credenciais e os dados de usuários não fazem parte da publicação.

## Validação e operação

O Youkai está em operação no Discord. Suas funcionalidades foram testadas durante o desenvolvimento e validadas no ambiente de uso da comunidade, conforme o acompanhamento do responsável pelo projeto. A versão 4.0.5 também passou por verificação estática de sintaxe dos 30 arquivos Python.

O desenvolvimento é contínuo, com foco na estabilidade, na manutenção dos módulos e no aprimoramento das operações.

## Autor

[Revyd Ribeiro Oliveira](https://github.com/Cuca-Lereio) — formado em Análise e Desenvolvimento de Sistemas.

Projeto independente, sem afiliação oficial ao Discord ou à HoYoverse.
