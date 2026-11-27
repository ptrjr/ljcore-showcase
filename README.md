# LJ Core

**Desenvolvimento encerrado. Versão preservada para portfólio, demonstração e estudo, sem manutenção ativa.**

**[Acessar o código-fonte e as instruções da demonstração →](https://github.com/ptrjr/ljcore-demo)**

Este repositório reúne a apresentação do projeto. A versão demonstrativa pública está em [`ptrjr/ljcore-demo`](https://github.com/ptrjr/ljcore-demo), com dados fictícios e integrações externas desativadas no modo demo. O repositório original permanece privado.

## Problema e proposta

O LJ Core surgiu de necessidades identificadas na rotina profissional: organizar equipes, obras e registros de jornada distribuídos entre planilhas e comunicações operacionais. O projeto reuniu esses fluxos em uma aplicação web para facilitar a consulta, a conferência e o acompanhamento das operações.

Não são apresentadas métricas comprovadas de redução de tempo ou de erros.

## Funcionalidades implementadas

### Gestão operacional

- Organização de equipes e escalações próprias, terceirizadas ou mistas.
- Vinculação de veículos, líderes e integrantes.
- Registro de obras, serviços, contratantes e períodos.
- Associação de múltiplas obras a uma escalação.
- Planejamento de entregas e montagens, reforço de equipe e registro de conflitos de recursos.
- Conclusão e retificação de escalações, acompanhamento de obras pendentes e reescalação.
- Preparação e cópia de mensagens para comunicação operacional.
- Filtros por período e impressão de informações.

### Controle de ponto

- Importação de planilhas e conferência de registros de jornada.
- Cadastro de funcionários e acompanhamento de vínculos contratuais.
- Calendário com feriados e exceções de jornada.
- Cálculo de carga horária, horas registradas, extras, faltas e saldo.
- Identificação de registros incompletos e inconsistências.
- Comparação de registros de ponto com informações de rastreamento.
- Ajustes manuais, banco de horas e fechamento por competência.
- Relatórios operacionais, mensais e de faltas, com exportação em Excel.

## Minha participação

Desenvolvi o projeto a partir da experiência com os processos operacionais e administrativos. Minha participação incluiu:

- Identificação das necessidades e detalhamento de requisitos.
- Definição de regras de negócio e comportamento esperado dos fluxos.
- Construção e refinamento de prompts para desenvolvimento assistido por IA.
- Acompanhamento da implementação e análise das alterações.
- Testes manuais, identificação de bugs e validação das correções.
- Evolução iterativa das interfaces e funcionalidades.

O desenvolvimento contou com assistência de IA na elaboração e revisão de código e documentação.

## Tecnologias utilizadas

| Área | Tecnologias |
| --- | --- |
| Backend | Node.js, TypeScript e Express |
| Persistência | SQLite com `node:sqlite` |
| Interface web | HTML, CSS e JavaScript |
| Planilhas | ExcelJS e read-excel-file |
| Testes | Runner nativo do Node.js e Playwright |
| Versionamento | Git e GitHub |

## Demonstração pública

O [repositório da demo](https://github.com/ptrjr/ljcore-demo) contém o código-fonte sanitizado, os pré-requisitos, as instruções de instalação e os comandos de teste.

A demonstração roda localmente, cria seu próprio banco SQLite com dados fictícios e dispensa credenciais ou contas externas. No modo demo, as integrações com Secullum e Khronos, os agendadores e os envios externos ficam desativados.

Não há uma aplicação de produção hospedada. O projeto está preservado para demonstração e estudo, sem continuidade de desenvolvimento ou manutenção ativa.

## Autor e contato

**Mauricio Petri Junior**

- [LinkedIn](https://www.linkedin.com/in/mauricio-petri-junior-a1333a249/)
- [GitHub](https://github.com/ptrjr)
