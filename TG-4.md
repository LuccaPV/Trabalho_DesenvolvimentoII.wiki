**Integrantes do Grupo:**

Carlos Gabriel - TIA: 42271738

Lucca Pivoto - TIA: 32314639

# Diagrama com Padrões GRASP

![Revisão Prova ](https://github.com/LuccaPV/Trabalho_DesenvolvimentoII/assets/146880715/9157d00d-695d-4e1e-ac6e-8ac14b35ad4e)

## Quais pontos do padrão GRASP nós utilizamos?

### 1.Especialista em Informação:
O padrão foi aplicado para atribuir a responsabilidade de gerenciar as informações de planos e datas de atendimento à classe Agenda. Essa classe possui o conhecimento sobre a disponibilidade de planos e datas, tornando-a a mais adequada para gerenciar essas informações.<br>
**Motivação:**
* A classe Agenda possui acesso direto aos dados de planos e datas de atendimento, o que facilita a manipulação e consulta desses dados.
* A aplicação do padrão promove a coesão da classe Agenda, concentrando em um único local a responsabilidade pelas informações de planos e datas de atendimento.
* Facilita a manutenção do código, pois as alterações nas informações de planos e datas de atendimento serão centralizadas na classe Agenda.

### 2.Creator:
O padrão Creator foi aplicado para atribuir a responsabilidade de criar instâncias das classes Consulta à classe ctlContrato. Essa classe possui o contexto necessário para criar essas instâncias, como as informações do usuário e os dados do plano selecionado.<br>
**Motivação:**
* A classe ctlContrato possui acesso direto às informações do usuário e aos dados do plano selecionado, o que facilita a criação das instâncias das classes Consulta.
* A aplicação do padrão Creator promove a coesão da classe ctlContrato, concentrando em um único local a responsabilidade pela criação das instâncias das classes Consulta.

### 3. Controller:
O padrão Controller foi aplicado para atribuir a responsabilidade de controlar o fluxo da aplicação à classe telaAplicativo. Essa classe recebe as ações do usuário e aciona os métodos das outras classes para executar as tarefas desejadas.

**Motivação:**
* A classe telaAplicativo possui a visão geral da aplicação e é a mais adequada para controlar o fluxo da execução.
* A aplicação do padrão Controller promove a coesão da classe telaAplicativo, concentrando em um único local a responsabilidade pelo controle do fluxo da aplicação.
* A utilização do padrão Controller facilita a manutenção do código, pois as alterações no fluxo da aplicação serão centralizadas na classe telaAplicativo.


