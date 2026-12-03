# ISW-038 – Laboratório de Desenvolvimento Multiplataforma

![Fatec Mauá](https://img.shields.io/badge/Fatec-Mau%C3%A1-C8102E)
![Modalidade](https://img.shields.io/badge/modalidade-semipresencial-0E7C86)
![Carga horária](https://img.shields.io/badge/carga%20hor%C3%A1ria-80%20aulas-0B2A3C)

Repositório oficial da disciplina **ISW-038 – Laboratório de Desenvolvimento Multiplataforma (semipresencial)** da Fatec Mauá.
Aqui ficam os materiais das aulas, os enunciados das entregas e o modelo de repositório que cada equipe deve seguir.

**Professor:** Anderson Silva Vanin · [LinkedIn](https://www.linkedin.com/in/anderson-vanin)

---

## Sumário

- [Sobre a disciplina](#sobre-a-disciplina)
- [Projeto integrador](#projeto-integrador)
- [Cronograma](#cronograma)
- [Ferramentas](#ferramentas)
- [Avaliação](#avaliação)
- [Equipes](#equipes)
- [Como entregar as atividades](#como-entregar-as-atividades)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Referências](#referências)

---

## Sobre a disciplina

### Objetivo

Implementar um software que integra aplicações **web, mobile e desktop**, alimentadas por **sensores IoT**, aplicando conhecimentos de engenharia de software, programação e gestão de projetos, e atendendo a requisitos de **transparência** das aplicações.

### Ementa

| Eixo | Conteúdo |
|---|---|
| Sistemas distribuídos | Concorrência, openness e escalabilidade |
| Mensageria | Protocolos de comunicação entre sistemas (MQTT) |
| Brokers | Recepção e distribuição de dados |
| Dados em grande escala | Armazenamento de alto volume (NoSQL) |
| Data streaming | Mineração de dados em tempo real |
| TDD | Desenvolvimento dirigido a testes |
| Versionamento | Controle de versão com Git e GitHub |
| IoT | Sensores para captura de dados |

### Carga horária

| Total | Remotas | Presenciais |
|---|---|---|
| 80 aulas | 60 aulas | 20 aulas, em 5 encontros (semanas 1, 8, 12, 16 e 20) |

---

## Projeto integrador

Ao longo do semestre, cada equipe constrói um **sistema de monitoramento ambiental em tempo real**: medir temperatura, umidade e luminosidade de um ambiente, guardar o histórico, detectar situações anormais e mostrar tudo na web, no celular e no computador.

```mermaid
flowchart LR
    A["Sensores<br/>ESP32 + DHT22 e LDR<br/>(Wokwi)"] -->|MQTT| B["Broker MQTT<br/>(HiveMQ)"]
    B --> C["Processamento<br/>Python: tratamento,<br/>média móvel e alertas"]
    C --> D[("Banco NoSQL<br/>(Firebase)")]
    D --> E["Web<br/>(Streamlit)"]
    D --> F["Mobile<br/>(App Inventor)"]
    D --> G["Desktop<br/>(PWA)"]
```

Cada caixa do diagrama corresponde a uma entrega do semestre. No fim, o sistema funciona de ponta a ponta.

---

## Cronograma

| Sem. | Tema | Modalidade | Entrega |
|:---:|---|:---:|---|
| 1 | Apresentação da disciplina, equipes e contas | **Presencial** | Equipes formadas e contas criadas |
| 2 | Lógica e Python I | Remoto | Regras de alerta no Colab |
| 3 | Lógica e Python II + Git | Remoto | Funções de média; repositório da equipe criado |
| 4 | Dicionários e JSON | Remoto | Leituras em JSON versionadas no GitHub |
| 5 | IoT no Wokwi | Remoto | Simulação com dois sensores |
| 6 | Sistemas distribuídos | Remoto | Diagrama da arquitetura no repositório |
| 7 | Introdução ao MQTT | Remoto | Publicar e assinar mensagens no broker |
| 8 | Sensor → broker → Python | **Presencial** | Sensor publicando e script recebendo |
| 9 | Bancos de dados para grande volume | Remoto | Banco criado e estrutura definida |
| 10 | Gravação e consulta | Remoto | Dados indo do sensor ao banco |
| 11 | Conceitos de streaming | Remoto | Média móvel sobre as leituras |
| 12 | Detecção de anomalias e alertas | **Presencial** | Alertas automáticos em tempo real |
| 13 | Painel web I | Remoto | Painel com dados em tempo real |
| 14 | Painel web II | Remoto | Dashboard publicado |
| 15 | Aplicativo mobile | Remoto | App funcionando no celular |
| 16 | Desktop e multiplataforma | **Presencial** | Versão desktop e três interfaces integradas |
| 17 | TDD básico | Remoto | Testes passando no repositório |
| 18 | Integração de ponta a ponta | Remoto | Sistema integrado e README completo |
| 19 | Ensaio e ajustes finais | Remoto | Versão final pronta |
| 20 | Apresentação e retrospectiva | **Presencial** | Entrega final e avaliação |

> As datas exatas dos encontros presenciais seguem o calendário oficial da Fatec Mauá e serão informadas no ambiente virtual.

---

## Ferramentas

Todas as ferramentas são **gratuitas** e funcionam **no navegador**, sem instalação.

| Ferramenta | Uso | Link |
|---|---|---|
| Google Colab | Programação em Python | [colab.research.google.com](https://colab.research.google.com) |
| GitHub | Versionamento e entregas | [github.com](https://github.com) |
| Wokwi | Simulador de ESP32 e sensores | [wokwi.com](https://wokwi.com) |
| HiveMQ (broker público) | Broker MQTT | [hivemq.com/public-mqtt-broker](https://www.hivemq.com/public-mqtt-broker/) |
| MQTTX Web | Cliente MQTT para testes | [mqttx.app/web-client](https://mqttx.app/web-client) |
| Firebase | Banco de dados na nuvem | [console.firebase.google.com](https://console.firebase.google.com) |
| Streamlit Community Cloud | Painel web | [share.streamlit.io](https://share.streamlit.io) |
| MIT App Inventor | Aplicativo mobile em blocos | [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) |
| draw.io | Diagramas de arquitetura | [app.diagrams.net](https://app.diagrams.net) |

**Contas necessárias (criar na semana 1):** Google, GitHub, Wokwi e Firebase.

---

## Avaliação

A avaliação é **contínua**, ao longo de todo o semestre.

| Critério | O que é observado |
|---|---|
| Assiduidade | Presença nos 5 encontros presenciais e acompanhamento regular das aulas remotas |
| Participação em sala | Perguntar, contribuir nas discussões, ajudar colegas e se envolver nas atividades práticas |
| Entrega das atividades em dia | Cada bloco tem uma entrega com prazo; entregar no prazo faz parte da nota |
| Qualidade das entregas | Funcionamento, organização do código, testes e documentação (ver rubrica) |
| Trabalho em equipe | Contribuição visível no repositório, cumprimento do papel e colaboração |
| Projeto integrado final | Sistema funcionando de ponta a ponta e apresentação das decisões técnicas |

Aprovação: média e frequência mínimas conforme o Regulamento Geral dos Cursos de Graduação das Fatecs e o plano de ensino.

### Rubrica de qualidade das entregas

| Critério | Insuficiente (0 a 4) | Básico (5 a 6) | Bom (7 a 8) | Excelente (9 a 10) |
|---|---|---|---|---|
| Funcionamento | Não executa ou não foi entregue | Executa só parte do fluxo | Fluxo completo, com pequenas falhas | Fluxo completo e estável, trata falhas |
| Arquitetura e integração | Partes isoladas, sem integração | Integração parcial entre as camadas | Sensor, broker, banco e interfaces integrados | Integração completa, com decisões justificadas |
| Código e testes | Sem organização e sem testes | Funciona, mas com poucos testes | Organizado, testes principais passando | Legível, testes cobrindo as regras de negócio |
| Versionamento e documentação | Sem commits regulares nem README | Commits esporádicos, README mínimo | Commits frequentes, README com instruções | Histórico claro de todos, README com arquitetura |
| Equipe e comunicação | Não participa | Participa pouco, explica só em parte | Participa e explica a própria parte | Explica o sistema todo e as decisões |

Cada critério recebe uma nota de 0 a 10; a nota da entrega é a média dos cinco critérios.

---

## Equipes

Equipes de **4 a 5 integrantes**. Os papéis se revezam a cada bloco, para que todos passem por todas as partes do sistema.

| Papel | Responsabilidade |
|---|---|
| Facilitação | Organiza o quadro de tarefas e as entregas (papel de Scrum Master) |
| IoT | Lidera sensores, ESP32 e publicação no broker |
| Dados | Lidera scripts, banco de dados e processamento |
| Interfaces | Lidera painel web, app mobile e versão desktop |
| Qualidade | Lidera testes, README e documentação |

> **Todos programam:** o papel define quem lidera aquela parte, não quem a faz sozinho.

Cada equipe escolhe um **nome**, usado no repositório e nos tópicos MQTT. Exemplo: `lab/equipe-aurora/temperatura`.

---

## Como entregar as atividades

1. Uma pessoa da equipe cria o repositório a partir deste modelo (**Use this template** → **Create a new repository**), com o nome `isw038-<nome-da-equipe>`.
2. Adicione os colegas e o professor como colaboradores (**Settings** → **Collaborators**).
3. Cada integrante faz os próprios commits, com mensagens claras. O histórico de commits mostra a contribuição de cada um.
4. Ao terminar uma entrega, crie uma **release** com o nome do bloco (ex.: `bloco-03-mensageria`) e envie o link no ambiente virtual.
5. Prazo: até o início da aula seguinte ao fim do bloco, salvo indicação diferente no enunciado.

### Boas práticas de commit

```text
feat: publica leitura de temperatura no broker
fix: corrige conversão de umidade para porcentagem
test: adiciona teste da regra de alerta
docs: atualiza diagrama da arquitetura
```

---

## Estrutura do repositório

Estrutura sugerida para os repositórios das equipes:

```text
isw038-<nome-da-equipe>/
├── README.md            # descrição do projeto, arquitetura e como executar
├── docs/
│   └── arquitetura.png  # diagrama da arquitetura (draw.io)
├── iot/                 # código do ESP32 e link da simulação no Wokwi
├── processamento/       # scripts Python: assinante MQTT, tratamento e alertas
├── notebooks/           # notebooks do Colab usados nas atividades
├── web/                 # painel Streamlit
├── mobile/              # projeto do App Inventor (.aia)
└── tests/               # testes automatizados (pytest)
```

---

## Referências

- COULOURIS, G. et al. *Sistemas distribuídos: conceitos e projeto*. 5. ed. Porto Alegre: Bookman, 2013.
- TANENBAUM, A. S.; VAN STEEN, M. *Sistemas distribuídos: princípios e paradigmas*. 2. ed. São Paulo: Pearson, 2007.
- VAN STEEN, M.; TANENBAUM, A. S. *Distributed systems*. 4. ed. 2023. Disponível gratuitamente em [distributed-systems.net](https://www.distributed-systems.net).
- KLEPPMANN, M. *Designing data-intensive applications*. Sebastopol: O'Reilly, 2017.
- BECK, K. *Test-driven development: by example*. Boston: Addison-Wesley, 2002.
- CHACON, S.; STRAUB, B. *Pro Git*. 2. ed. Apress, 2014. Disponível em português em [git-scm.com/book/pt-br](https://git-scm.com/book/pt-br).
- SOMMERVILLE, I. *Engenharia de software*. 10. ed. São Paulo: Pearson, 2018.
- OASIS. *MQTT version 5.0*. 2019. Disponível em [docs.oasis-open.org/mqtt](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html).

---

<sub>Fatec Mauá · ISW-038 Laboratório de Desenvolvimento Multiplataforma · Prof. Anderson Silva Vanin</sub>
