# Linguagem Visual B5 para Descoberta e Execução de Negócios

## 1. Introdução

A Linguagem Visual B5 é uma notação projetada para representar, de forma unificada, os fluxos de negócio e suas correspondências técnicas em sistemas de software.  
Sua concepção busca reduzir a distância entre o raciocínio de negócio e a modelagem arquitetural, permitindo que uma mesma representação seja útil tanto para análise de domínio quanto para design de soluções.

A B5 propõe um conjunto mínimo de elementos visuais e semânticos capazes de descrever:
- Atores e interfaces envolvidos;
- Ações e políticas executadas;
- Eventos e dados que sustentam a decisão;
- Contextos de responsabilidade e monitoramento.

---

## 2. Propósito

A Linguagem Visual B5 tem como objetivo fornecer uma estrutura metodológica para **descoberta, modelagem e execução de fluxos de negócio**.  
Seu propósito é permitir que analistas, arquitetos e times técnicos compartilhem uma visão comum sobre:
- O que acontece no negócio;
- Por que acontece;
- Em que contexto ocorre;
- Como as decisões e reações se encadeiam.

A B5 elimina a ambiguidade típica de notações genéricas ao adotar uma semântica específica para cada elemento, priorizando legibilidade, rastreabilidade e alinhamento com o comportamento do domínio.

---

## 3. Princípios Fundamentais (B5)

A notação é sustentada por cinco princípios que definem o acrônimo **B5**:

### 3.1 Clareza
Cada elemento deve comunicar sua intenção de forma inequívoca.  
A B5 evita símbolos ambíguos ou sobrecarregados de significado.  
O objetivo é que qualquer leitor compreenda a função de cada parte do fluxo sem necessidade de legenda adicional.

### 3.2 Semântica
Os nomes, formas e cores possuem significado fixo e consistente.  
Um mesmo símbolo sempre representa o mesmo tipo de comportamento em qualquer diagrama B5.  
A consistência semântica é requisito para garantir que as representações possam ser automatizadas e traduzidas em artefatos técnicos.

### 3.3 Encadeamento
Os fluxos são construídos com base em relações de causalidade explícitas entre eventos, ações e políticas.  
Cada evento deve ser consequência de uma ação ou política, e cada política deve derivar de um evento anterior.  
Essa regra cria um fluxo de execução previsível e rastreável.

### 3.4 Contexto
Cada agrupamento representa um limite de responsabilidade.  
Contextos isolam decisões, execuções e observações, permitindo decompor um domínio complexo em módulos autônomos.  
A B5 reconhece três tipos principais de contexto: **decisão**, **execução** e **monitoramento**.

### 3.5 Observabilidade
Toda execução de negócio deve poder ser observada.  
Eventos de falha, compensação ou exceção são elementos de primeira classe e devem ser representados com a mesma importância dos fluxos de sucesso.  
O objetivo é permitir visibilidade completa do comportamento do sistema, inclusive em cenários anômalos.

---

## 4. Elementos da Linguagem

A Linguagem Visual B5 é composta por sete elementos principais.  
Cada elemento representa uma categoria conceitual e possui comportamento e papel definidos.

### 4.1 Ator
Entidade humana que interage com o fluxo.  
Representa o ponto de origem ou destino das ações de negócio.  
Todo fluxo inicia e/ou termina em um ator.

### 4.2 Interface
Canal de comunicação entre o ator e o sistema.  
Pode ser uma tela, aplicativo, portal ou integração.  
A interface não executa lógica de negócio, apenas transmite intenções e resultados.

### 4.3 Ação
Operação executável que altera o estado do domínio ou produz um evento.  
Uma ação é sempre iniciada por um ator, interface ou política.  
Corresponde a um comando de aplicação ou caso de uso.

### 4.4 Política
Regra de negócio que define condições, restrições ou reações.  
Existem dois tipos:
- **Política determinística:** define o resultado de uma decisão dentro de uma ação.
- **Política reativa:** define uma reação a um evento, disparando novas ações.

### 4.5 Evento
Resultado factual de uma ação ou política.  
Representa o que ocorreu, e não o que se pretende fazer.  
Eventos podem ser de sucesso, exceção ou falha.  
Servem como pontos de encadeamento entre contextos.

### 4.6 Dado
Informação utilizada ou produzida no fluxo.  
Pode ser de entrada, contexto ou saída.  
Os dados fornecem sustentação à execução das políticas e ações.

### 4.7 Contexto
Bloco lógico que agrupa ações, políticas e eventos relacionados a uma mesma responsabilidade.  
Os contextos permitem estruturar o fluxo em módulos semânticos.  
Três tipos são reconhecidos:
- **Decisão:** onde ocorre avaliação e julgamento.  
- **Execução:** onde ocorre materialização e criação de artefatos.  
- **Monitoramento:** onde ocorre observação, registro e compensação.

---

## 5. Regras de Encadeamento

A Linguagem Visual B5 define regras explícitas de relação entre os elementos, com base em causalidade e temporalidade.

1. **Atores** interagem por meio de **interfaces**.  
2. **Interfaces** disparam **ações**.  
3. **Ações** podem invocar **políticas determinísticas** para decidir resultados.  
4. **Políticas** produzem **eventos**.  
5. **Eventos** podem gerar **políticas reativas**, que disparam novas **ações**.  
6. **Ações** e **eventos** compartilham e produzem **dados**.  
7. **Contextos** agrupam os elementos que compartilham uma mesma responsabilidade.

Essa estrutura cria fluxos do tipo:

```
Ator → Interface → Ação → Política → Evento → (Política Reativa) → Nova Ação
```

Os eventos de exceção ou falha podem gerar fluxos paralelos de compensação e monitoramento.

---

## 6. Convenções Visuais

A padronização de cor, forma e borda é essencial para manter a clareza e coerência da notação.

| Elemento | Cor (HEX) | Forma / Borda | Observação |
|-----------|------------|----------------|-------------|
| Ator | #82B366 | Retângulo arredondado | Representa entidade humana |
| Interface | #FFFFFF | Retângulo com borda fina (#666666) | Representa canal de interação |
| Ação | #3D85C6 | Retângulo sólido | Comando ou operação |
| Política | #EAD1DC | Retângulo com borda sólida ou tracejada | Determinística (sólida) / Reativa (tracejada) |
| Evento (sucesso) | #FFD966 | Retângulo sólido | Representa resultado positivo |
| Evento (exceção/falha) | #F4B183 | Retângulo com borda tracejada | Representa desvio ou erro |
| Dado | #CBBBEF | Retângulo de canto dobrado | Representa informação de contexto |
| Contexto | #FCE5CD | Caixa de agrupamento com borda escura | Representa limite de responsabilidade |
| Monitoramento | #D9D2E9 | Caixa inferior separada | Representa observação e log |
| Evento terminal | #999999 | Retângulo sólido | Representa encerramento do fluxo |

---

## 7. Aplicação Metodológica

A Linguagem Visual B5 pode ser aplicada em três fases do ciclo de descoberta e design de sistemas:

### 7.1 Descoberta
Identificação dos atores, eventos e dados principais do domínio.  
Essa etapa visa construir o entendimento narrativo do negócio, priorizando clareza sobre completude.

### 7.2 Modelagem
Estruturação dos fluxos de decisão, execução e monitoramento, com foco em encadeamento entre eventos e políticas.  
Nesta fase, são definidos os contextos e suas interações.

### 7.3 Execução
Transformação dos elementos visuais em componentes arquiteturais.  
Ações tornam-se casos de uso, políticas tornam-se regras de domínio e eventos tornam-se integrações ou mensagens.

---

## 8. Interpretação Arquitetural

A B5 possui mapeamento direto para arquitetura de software orientada a domínio.

| Elemento B5 | Equivalente Técnico | Camada Arquitetural |
|--------------|--------------------|----------------------|
| Ator / Interface | Adaptador de entrada | Interface / API |
| Ação | Caso de uso / Application Service | Camada de aplicação |
| Política | Regra de domínio / Domain Service | Camada de domínio |
| Evento | Domain Event / Integration Event | Camada de integração |
| Dado | DTO / VO | Camada de aplicação ou domínio |
| Contexto | Bounded Context / Microserviço | Camada organizacional |
| Monitoramento | Logging / Observability / Saga | Cross-cutting concern |

---

## 9. Boas Práticas

- Mantenha a nomenclatura orientada ao negócio, não à implementação.  
- Use sempre verbos no infinitivo para ações e políticas.  
- Nomeie eventos no particípio, representando o que ocorreu.  
- Evite múltiplos significados para a mesma cor ou forma.  
- Limite o número de elementos por contexto para preservar legibilidade.  
- Utilize o monitoramento em todos os fluxos que contenham falhas ou exceções.  
- Reforce causalidade: toda ação deve derivar de uma intenção, e todo evento deve gerar uma consequência.  

---

## 10. Conclusão

A Linguagem Visual B5 representa um método estruturado para modelagem de negócio orientada à execução.  
Seu diferencial está na convergência entre expressividade visual e precisão arquitetural.  
Com um conjunto reduzido e coerente de elementos, a B5 possibilita alinhar analistas, engenheiros e stakeholders em torno de uma representação única e rastreável de valor de negócio.

A B5 não é apenas uma notação; é uma forma de pensar o fluxo de valor de forma causal, contextual e observável.

---
