# br.toe.engine.event

## Introdução

O sistema de eventos tem o objetivo simples de permitir ao código cliente ser notificado de eventos ocorridos no engine. Através deste conceito de publicação de eventos os subsistemas do engine reagem um ao outro.

Existem duas categorias de eventos, os que precisam do contexto de renderização, que são filhos de `GPUBoundEvent`, e os que não precisam, que são filhos de `CPUBoundEvent`. Os eventos `CPUBoundEvent` são processado na thread GameLoop e os eventos `GPUBoundEvent` são processadas na thread Renderer.

## Pub/Sub

Para entendermos melhor a mecânica do subsistema de eventos vamos criar dois eventos e realizar seu processamento.

### Emitindo Eventos

Vamos imaginar que em nosso jogo feito com o TOE Engine queremos computar o tempo suspenso do jogo. Para este fim vamos criar o evento abaixo

```java
public final class JogoPausadoEvent extends CPUBoundEvent {}
```

Este é um evento simples somente precisa nos dizer que o jogo foi _pausado_. Na hierarquia de classe do evento temos o método `long getTimestamp()` que nos informa o momento, em nanosegundos, da criação do evento e vamos usar essa informação. Para calcular o tempo de inatividade precisamos da informação de quando o jogo voltou a ser executado. Para este fim vamos criar então outro evento.

```java
public final class JogoRetomadoEvent extends CPUBoundEvent {}
```

Assumindo então que temos um belo botão para pausar/retomar a execução do jogo, no código executado pelo botão vamos disparar o evento
```java
EventBus.post(new JogoPausadoEvent())
.
.
.
EventBus.post(new JogoRetomadoEvent())
```

### Processando Eventos

O primeiro passo para processar um evento e informar para o `EventBus` que temos interesse em ser notificados de um determinado evento. Vamos então criar a classe que processa os eventos que definimos mais a cima.


```java
public final class MeuProcessadorDeEventos {
  private long duracaoPausa;

  @Listener
  void processarJogoPausado(JogoPausadoEvent evento) {
    duracaoPausa = evento.getTimestamp();
  }

  @Listener
  void processarJogoRetomado(JogoRetomadoEvent evento) {
    duracaoPausa = evento.getTimestamp() - duracaoPausa;
  }
}
```

Observe que na classe acima a anotação `@Listener`. Essa anotação marca o método como interessado em processar um evento. O evento concreto que será processado pelo método é definido no próprio parâmetro. Agora que temos a classe definida basta efetivar o registro através do código abaixo

```java
EventBus.subscribe(MeuProcessadorDeEventos.class);
```