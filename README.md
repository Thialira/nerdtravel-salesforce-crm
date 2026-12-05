# ✈️ NerdTravel — CRM de Gestão de Agência de Viagens (Salesforce)

Projeto prático desenvolvido no curso da Corporação Salesforce com arquitetura declarativa na plataforma **Salesforce Lightning**, desenvolvido para gerenciar o ciclo completo de uma agência de viagens: catálogo de destinos, montagem de pacotes turísticos, controle de reservas, fidelização automática de clientes VIP e análise executiva de faturamento.

---

## 🎯 Problema de Negócio & Solução

Agências de viagens precisam conectar múltiplos destinos a pacotes personalizados com atividades opcionais ou inclusas, além de controlar reservas por cliente e identificar automaticamente viajantes recorrentes/confirmados.

A solução foi estruturada aplicando boas práticas de modelagem de dados e automação nativa do Salesforce (**No-Code / Low-Code**):

* **Modelagem Relacional Completa:** Uso estratégico de relacionamentos *Lookup*, *Master-Detail* e **Objeto de Junção** para resolver associações muitos-para-muitos ($N:N$).
* **Integridade de Dados:** Dependência de campos (*Field Dependency*), fórmulas dinâmicas e regras de validação (*Validation Rules*).
* **Automação Declarativa:** *Record-Triggered Flow* otimizado para promoção automática de clientes ao status VIP.
* **Business Intelligence:** Relatórios hierárquicos e painel gerencial com métricas financeiras em Real (`BRL`).

---

## 🗂️ Arquitetura do Modelo de Dados

![Diagrama Entidade-Relacionamento](screenshots/Diagrama%20ER.png)

### Objetos e Relacionamentos Implementados

| Objeto | Tipo | Descrição e Relacionamentos |
| :--- | :--- | :--- |
| **`Cliente__c`** | Personalizado | Cadastro de viajantes com cálculo automático de idade via fórmula e relacionamento *Lookup* com o objeto padrão **`User`** (`Consultor Responsável`). |
| **`Destino__c`** | Personalizado | Catálogo geográfico com **Dependência de Campo** entre `Continente` (controlador) e `País` (dependente). |
| **`Pacote_de_Viagem__c`** | Personalizado | Filho (*Master-Detail*) de `Destino__c`. Contém cálculo dinâmico de preço total e campo **Roll-Up Summary** que contabiliza automaticamente o total de reservas vinculadas. |
| **`Atividade_Turistica__c`** | Personalizado | Catálogo de passeios e experiências com duração estimada e custo adicional. |
| **`Pacote_de_Atividade__c`** | Objeto de Junção | Resolve o relacionamento $N:N$ entre `Pacote_de_Viagem__c` e `Atividade_Turistica__c` via dois relacionamentos *Master-Detail*, controlando ordem de exibição e itens inclusos por padrão. |
| **`Reserva__c`** | Objeto de Junção | Conecta `Cliente__c` e `Pacote_de_Viagem__c` (*Master-Detail*). Utiliza numeração automática (`RES-{0000}`), controle de status e validação de datas. |

### Modelo em Ação (Fórmulas, Roll-Up Summary e Listas Relacionadas)

![Detalhes do Pacote de Viagem - Parte 1](screenshots/Modelo%20em%20A%C3%A7%C3%A3o%2001.png)

![Detalhes do Pacote de Viagem - Parte 2](screenshots/Modelo%20em%20A%C3%A7%C3%A3o%2002.png)

---

## ⚙️ Regras de Negócio & Automações

### 1. Regra de Validação (`Impedir_Reserva_No_Passado`)
Impede o cadastro de novas reservas com data retroativa, permitindo apenas edições em registros já existentes:

```sql
ISNEW() && DATEVALUE(Data_da_Reserva__c) < TODAY()
```

### 2. Automação via Flow (`Atualizar_Cliente_VIP_Na_Reserva`)
* **Gatilho:** *Record-Triggered Flow* executado após o salvamento (*Actions and Related Records*) no objeto `Reserva__c`.
* **Condição de Entrada:** Disparado **apenas quando** o registro é criado ou atualizado para atender à condição `Status_da_Reserva__c = "Confirmada"` (evitando reprocessamento desnecessário).
* **Ação:** Localiza o registro pai em `Cliente__c` (`Id = {!$Record.Cliente__c}`) e atualiza o campo `Cliente_Vip__c` para `True`.

![Fluxo de Automação VIP](screenshots/Automa%C3%A7%C3%A3o.png)

---

## 📊 Relatórios e Painel Executivo

Construção do relatório `Vendas por Pacote de Viagem` (baseado no tipo de relatório `Clientes com reservas e pacote de viagens`), alimentando o **Painel Executivo NerdTravel** com dois componentes visuais:

* **Gráfico de Colunas Verticais:** Comparativo de faturamento exibindo a **Soma de Valor Pago (`R$`)** no Eixo Y por **Pacote de Viagem (`Nome do Pacote`)** no Eixo X.
* **Indicador de Métrica (KPI):** Card executivo destacando a receita total consolidada (**R$ 23k**) em tempo real.

![Painel Executivo NerdTravel](screenshots/Painel%20Executivo%20NerdTravel.png)

---

## 🧪 Cenários de Teste Validados

- [x] **Dependência de Campos:** Filtragem dinâmica de países conforme o continente selecionado em `Destino__c`.
- [x] **Contagem Automática (Roll-Up Summary):** Criação de múltiplas reservas no mesmo pacote validando o incremento automático do contador no registro pai.
- [x] **Bloqueio de Data Retroativa:** Tentativa de inserção de reserva com data passada bloqueada pela *Validation Rule* com mensagem orientada ao usuário.
- [x] **Promoção VIP via Flow:** Alteração de reserva de `Pendente` para `Confirmada` atualizando o status VIP do cliente em tempo real, mantendo clientes com reservas pendentes intactos.

---

## 🛠️ Tecnologias & Recursos Utilizados

* **Plataforma:** Salesforce Lightning Experience (Developer Edition)
* **Ferramentas Nativas:** Object Manager, Schema Builder, Formula Fields, Roll-Up Summary Fields, Validation Rules, Flow Builder, Reports & Dashboards.

---

Desenvolvido por **Thiago Lira** — [LinkedIn](https://www.linkedin.com/in/thialira-suportetecnico/)
