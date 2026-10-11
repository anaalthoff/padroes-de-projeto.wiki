# Padrão Observer

## 1. Introdução

Este documento descreve o sistema **Rastreio de Pedidos**, desenvolvido como exemplo de aplicação do padrão de projeto **Observer**. O sistema simula o acompanhamento de um pedido de uma loja virtual: sempre que o pedido muda de situação, as partes interessadas são avisadas automaticamente.

O padrão Observer se encaixa naturalmente em situações em que a mudança de estado de um objeto precisa ser comunicada a vários outros. No Rastreio de Pedidos, ele permite que o pedido avise o cliente e a loja sem depender de nenhum dos dois diretamente. Com isso, o sistema fica mais fácil de manter e de estender: novos canais de aviso podem ser adicionados sem modificar o código que já existe.

## 2. O que o software faz

O sistema é uma página web simples, feita com HTML, CSS e JavaScript puro, sem bibliotecas externas. Ela é aberta diretamente no navegador.

Na página existe um pedido (Pedido #1) que passa pelas seguintes etapas, sempre nesta ordem:

| Ordem | Status | Significado |
|:---:|---|---|
| 1 | `RECEBIDO` | A loja recebeu o pedido |
| 2 | `PAGO` | O pagamento foi confirmado |
| 3 | `ENVIADO` | O pedido saiu para entrega |
| 4 | `ENTREGUE` | O cliente recebeu o pedido |

O usuário pode:

- **Avançar o status do pedido**, clicando no botão *"Avançar status"*. Ao chegar em `ENTREGUE`, novos cliques não têm efeito, pois não há etapa seguinte.
- **Inscrever ou cancelar a inscrição** de cada canal de aviso, marcando ou desmarcando as opções *"E-mail inscrito"* e *"Dashboard inscrito"*.

A cada mudança de status, dois canais reagem:

- **E-mail ao cliente:** simula o envio de um e-mail, exibindo na página uma mensagem como *"Para: cliente@exemplo.com — Seu pedido #1 mudou para PAGO."*. As mensagens se acumulam, formando um histórico.
- **Dashboard da loja:** exibe apenas o status atual do pedido, por exemplo *"Pedido #1: PAGO"*.

Se um canal estiver desinscrito, ele deixa de receber os avisos. Ao ser inscrito novamente, volta a recebê-los a partir da próxima mudança.

## 3. O problema

Num sistema de pedidos, várias partes precisam saber quando o status de um pedido muda: o cliente quer ser avisado, a loja quer acompanhar o andamento e, no futuro, outros canais podem ser necessários, como SMS, aplicativo ou registro de histórico.

A solução mais direta seria fazer o próprio pedido chamar cada uma dessas partes ao mudar de status:

```js
avancarStatus() {
  this.status = proximoStatus;
  enviarEmail(this);        // o Pedido precisa conhecer o e-mail
  atualizarDashboard(this); // o Pedido precisa conhecer o dashboard
  // cada novo canal exige alterar este método
}
```

Essa abordagem traz problemas:

1. **Alto acoplamento:** a classe `Pedido` passa a depender de todas as classes que querem ser avisadas.
2. **Dificuldade de extensão:** para adicionar um novo canal, é preciso modificar a classe `Pedido`, que já está pronta e testada.
3. **Pouca flexibilidade:** não é possível ligar ou desligar um canal enquanto o sistema está em execução sem encher o código de condições (`if`).
4. **Mistura de responsabilidades:** o pedido, que deveria apenas controlar o próprio status, passa também a saber como enviar e-mails e como atualizar painéis.

## 4. A solução com o padrão Observer

### 4.1 Definição do padrão

O padrão Observer tem como objetivo:

> Definir uma dependência um-para-muitos entre objetos para que, quando um objeto mudar de estado, os seus dependentes sejam notificados e atualizados automaticamente.

O objeto observado (**Subject**) mantém uma lista de observadores (**Observers**). Ele não sabe quem são esses observadores, apenas que todos possuem um método de atualização em comum. Quando seu estado muda, o Subject percorre a lista e chama esse método em cada um.

### 4.2 Aplicação no sistema

No Rastreio de Pedidos:

- **um** = o `Pedido`, que é o objeto observado;
- **muitos** = o `EmailObserver` e o `DashboardObserver`, que observam o pedido.

| Papel no padrão | Classe no sistema | Responsabilidade |
|---|---|---|
| **Subject** | `Subject` | Interface do objeto observado: `adicionarObserver`, `removerObserver` e `notificarObservers` |
| **Observer** | `Observer` | Interface dos observadores: `atualizar(pedido)` |
| **ConcreteSubject** | `Pedido` | Guarda o id, o status e a lista de observers. Ao mudar de status, notifica todos |
| **ConcreteObserver** | `EmailObserver` | Ao ser notificado, registra a mensagem de e-mail para o cliente |
| **ConcreteObserver** | `DashboardObserver` | Ao ser notificado, mostra o status atual no painel da loja |
| Apoio | `StatusPedido` | Lista os status possíveis e a ordem entre eles |

> **Observação sobre JavaScript:** a linguagem não possui o recurso `interface`. Por isso, `Subject` e `Observer` foram implementadas como classes base cujos métodos lançam um erro caso não sejam sobrescritos. As classes concretas herdam delas (`extends`) e implementam os métodos, cumprindo o mesmo papel de um contrato de interface.

### 4.3 Diagrama de classes

O diagrama de classes encontra-se no arquivo [`(https://github.com/anaalthoff/padroes-de-projeto/blob/master/docs/diagrama-classes.puml)`](diagrama-classes.puml), escrito em PlantUML. Nele, as classes estão coloridas de acordo com o papel que desempenham no padrão (veja a legenda do diagrama).

Os pontos principais do diagrama são:

- `Pedido` **implementa** `Subject`;
- `EmailObserver` e `DashboardObserver` **implementam** `Observer`;
- `Pedido` possui uma associação **1 para 0..\*** com `Observer`, que representa a dependência um-para-muitos da definição do padrão;
- essa associação aponta para a **interface** `Observer`, e não para as classes concretas. Isso evidencia que o pedido não depende dos canais específicos.

### 4.4 Funcionamento

O trecho central do padrão está na classe `Pedido`:

```js
avancarStatus() {
  const posicao = ORDEM_STATUS.indexOf(this.#status);
  if (posicao === ORDEM_STATUS.length - 1) {
    return; // já foi entregue
  }
  this.#status = ORDEM_STATUS[posicao + 1];
  this.notificarObservers();
}

notificarObservers() {
  for (const observer of this.#observers) {
    observer.atualizar(this);
  }
}
```

Quando o usuário clica em *"Avançar status"* com o pedido em `RECEBIDO`, acontece a seguinte sequência:

1. O pedido muda seu status para `PAGO`.
2. O pedido chama `notificarObservers()`.
3. Para cada observer inscrito, o pedido chama `atualizar(this)`, enviando a si mesmo como parâmetro.
4. O `EmailObserver` consulta o pedido (`getId()` e `getStatus()`) e acrescenta a mensagem de e-mail ao histórico.
5. O `DashboardObserver` consulta o pedido e atualiza o painel com o novo status.

Os dois observers recebem **o mesmo aviso**, mas reagem de **formas diferentes**. O pedido não sabe, nem precisa saber, o que cada um faz.

Quando o usuário desmarca *"E-mail inscrito"*, o sistema chama `pedido.removerObserver(emailObserver)`. A partir daí, apenas o dashboard é notificado. Ao marcar novamente, `pedido.adicionarObserver(emailObserver)` devolve o canal à lista.

## 5. Como o padrão ajuda a resolver o problema

Retomando os problemas da seção 3:

| Problema | Como o Observer resolve |
|---|---|
| Alto acoplamento | O `Pedido` conhece apenas a interface `Observer`. Em nenhum momento ele menciona e-mail ou dashboard. |
| Dificuldade de extensão | Um novo canal é apenas uma nova classe que implementa `Observer`. **Nenhuma linha da classe `Pedido` precisa ser alterada** (princípio aberto/fechado). |
| Pouca flexibilidade | Observers podem ser inscritos e removidos a qualquer momento, durante a execução, com `adicionarObserver()` e `removerObserver()`. |
| Mistura de responsabilidades | Cada classe tem uma única responsabilidade: o pedido controla o status, o `EmailObserver` avisa o cliente e o `DashboardObserver` atualiza o painel. |

Por exemplo, para adicionar avisos por SMS, bastaria criar a classe abaixo e inscrevê-la no pedido:

```js
class SmsObserver extends Observer {
  atualizar(pedido) {
    // enviar SMS com o novo status do pedido
  }
}

pedido.adicionarObserver(new SmsObserver());
```

A classe `Pedido` continua exatamente como estava.