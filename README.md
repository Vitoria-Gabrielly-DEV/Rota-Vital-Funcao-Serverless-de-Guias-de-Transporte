# Rota Vital — Função Serverless de Guias de Transporte

Atividade Individual 1 (Unidade II) da disciplina **Infraestrutura de Software** — Análise e Desenvolvimento de Sistemas (CESAR School 2026.2).

## Objetivo e Caminho Escolhido

O objetivo desta prática é construir, executar e observar o ciclo de vida de uma função serverless (*Function as a Service* — FaaS) responsável por gerar guias de transporte de bolsas de sangue no contexto do sistema **Rota Vital**, analisando na prática:

* *Cold start* vs. reaproveitamento do ambiente de execução (*warm start*);

* Ausência de estado garantido entre invocações (*stateless*);

* Limite máximo de tempo de execução (*timeout*).

**Caminho escolhido:** **Caminho A (Local)**, utilizando **AWS SAM CLI**, **Docker Desktop** e **Python**, emulando localmente o ambiente do AWS Lambda e do Amazon API Gateway.

## Pré-requisitos e Estrutura do Projeto

### Ferramentas necessárias

* **Docker Desktop** (motor ativo em execução)

* **AWS SAM CLI** (`sam --version`)

* **Python 3.12+**

### Estrutura de diretórios

```
rota-vital-serverless/
├── hello_world/
│   ├── __init__.py
│   ├── app.py              # Handler da função Lambda
│   └── requirements.txt    # Dependências da função
├── events/
│   └── pedido.json         # Evento JSON simulado do API Gateway (POST /guias)
├── evidencias/             # Capturas de tela dos comandos e saídas
├── template.yaml           # Definição IaC (AWS SAM) da função, rota HTTP e timeout
└── README.md               # Documentação, medições, respostas e declaração de IA

```

## Como Executar o Projeto Localmente

### 1. Compilar a função

Na raiz do projeto (onde está o `template.yaml`), execute o build:

```
sam build --use-container

```

### 2. Invocar a função diretamente com um evento simulado

Gere o payload no formato *AWS Proxy* do API Gateway e invoque a função duas vezes seguidas:

```
sam local generate-event apigateway aws-proxy --method POST --path guias \
  --body '{"requisicaoId":"R-001", "hospital": "H-Recife", "bolsas": ["O-NEG-0142"]}' \
  > events/pedido.json

sam local invoke -e events/pedido.json
sam local invoke -e events/pedido.json

```

### 3. Acionar a função via gatilho HTTP (`start-api`)

**Modo padrão (sem reaproveitamento de container):**

```
sam local start-api

```

Em outro terminal, execute 3 requisições consecutivas:

```
curl -X POST http://127.0.0.1:3000/guias \
  -H "Content-Type: application/json" \
  -d '{"requisicaoId": "R-002", "hospital": "H-Caruaru"}'

```

**Modo com reaproveitamento de ambiente (`--warm-containers LAZY`):**

```
sam local start-api --warm-containers LAZY

```

Repita as 3 chamadas `curl` acima em outro terminal e observe o incremento do campo `invocacaoNesteAmbiente`.

### 4. Testar o limite de tempo (`Timeout`)

Com `Timeout: 3` configurado em `Globals.Function` no `template.yaml`, envie uma requisição que força 5 segundos de espera:

```
curl -i -X POST http://127.0.0.1:3000/guias \
  -H "Content-Type: application/json" \
  -d '{"requisicaoId": "R-003", "demorar": true}'

```

Após observar o erro de timeout (`502 Bad Gateway`), altere `Timeout: 10` no `template.yaml`, recompile com `sam build --use-container`, reinicie a API e repita a chamada `curl` para validar o retorno `201 Created`.

## Medições e Resultados dos Experimentos

*(Preencha os campos marcados com `[PREENCHER]` com os valores exatos exibidos na linha `REPORT` do seu terminal)*

| Experimento | Parâmetro / Métrica | Valor Observado | 
| ----- | ----- | ----- | 
| **Invocação 1 (`sam local invoke`)** | `Init Duration` | `0.19 ms` | 
| **Invocação 1 (`sam local invoke`)** | `Duration` / `Billed Duration` | `3000.00 ms` / `3000 ms` | 
| **Invocação 2 (`sam local invoke`)** | `Init Duration` | `1.21 ms` | 
| **Invocação 2 (`sam local invoke`)** | `Duration` / `Billed Duration` | `3000.00 ms` / `3000 ms` | 
| **HTTP padrão (`start-api`)** | `invocacaoNesteAmbiente` (3 chamadas) | `1`, `1`, `1` | 
| **HTTP aquecido (`--warm-containers LAZY`)** | `invocacaoNesteAmbiente` (3 chamadas) | `1`, `2`, `3` | 
| **Timeout = 3s (`"demorar": true`)** | Status HTTP / Erro | `502 Bad Gateway` (`Task timed out after 3.00 seconds`) | 
| **Timeout = 10s (`"demorar": true`)** | Status HTTP / Duração | `201 Created` (`10000 ms`) | 

> As capturas de tela comprobatórias de todas as etapas acima estão salvas na pasta [`evidencias/`](./evidencias/).

## Respostas às Perguntas da Atividade

### 1. Por que a primeira invocação demorou mais que a segunda? O que acontece na fase de Init?

Na primeira vez que rodamos a função, ela passa pelo chamado cold start (partida a frio). Como o ambiente ainda não estava preparado, a plataforma precisa preparar tudo do zero antes de realmente processar o nosso pedido: ela baixa o código, inicia o Python e carrega tudo o que está fora da função principal (como os imports e a variável contador = 0) — é exatamente isso que acontece na fase de Init. Já na segunda chamada, se o ambiente ainda estiver ativo ("quente"), toda essa preparação inicial é pulada e o sistema vai direto para a execução do pedido, o que deixa a resposta bem mais rápida.

### 2. O que o campo `invocacaoNesteAmbiente` mostrou com e sem `--warm-containers`? O que isso diz sobre guardar estado numa variável global da função?

Sem usar o --warm-containers, o valor do campo invocacaoNesteAmbiente saiu sempre como 1 em todas as chamadas, porque o SAM criava e descartava um container novo a cada requisição. Quando ativamos o --warm-containers LAZY, o ambiente passou a ser reaproveitado entre uma chamada e outra, então o número foi subindo (1, 2, 3).

Na prática, isso mostra que não dá para confiar em variáveis globais para guardar informações importantes do sistema. O ambiente da função pode ser desligado ou recriado pela plataforma a qualquer momento sem aviso, zerando tudo o que estava na memória. Por isso, variáveis globais servem no máximo para reaproveitar algo temporário (como uma conexão), mas os dados reais da aplicação precisam sempre ser salvos fora da função, em um banco de dados ou cache.

### 3. O que aconteceu com `demorar = true`? Qual é o tempo máximo de uma execução no Lambda, e o que fazer com um trabalho mais longo?

Quando enviamos "demorar": true, a função ficou parada por 5 segundos por causa do time.sleep(5), mas como o limite configurado no template.yaml era de apenas 3 segundos, a execução foi cortada no meio e devolveu um erro de tempo limite (timeout). Depois que aumentamos o Timeout para 10 segundos e fizemos o sam build novamente, a requisição conseguiu esperar os 5 segundos e retornou o status 201 normalmente.   No AWS Lambda, o tempo máximo que uma única execução pode durar é de 15 minutos (900 segundos). Se precisarmos rodar um trabalho mais demorado que isso, não podemos deixar tudo em uma única função síncrona: o caminho é dividir a tarefa em etapas menores encadeadas, usar uma fila de mensagens (como o SQS) para processar aos poucos em segundo plano, ou rodar esse processo em um container tradicional (como o ECS/Fargate).   

### 4. Com os preços de `us-east-1` da aula (US\$ 0,20 por milhão de requisições e US$ 0,0000166667 por GB-s), quanto custa um milhão de execuções desta função com 128 MB e 100 ms?

Para chegar ao valor total, somamos o custo pela quantidade de chamadas com o custo pelo tempo e memória utilizados:   
-> Custo das requisições: Como são exatamente 1 milhão de chamadas e o preço é US$ 0,20 por milhão, essa parte dá US$ 0,20.   
-> Conversão das unidades: 128 MB equivalem a 0,125 GB (128 ÷ 1024), e 100 ms equivalem a 0,1 segundo (100 ÷ 1000).
-> Cálculo de GB-segundos: Multiplicamos as execuções pela memória e pelo tempo: 1.000.000 × 0,125 GB × 0,1 s = 12.500 GB-s.   
-> Custo de processamento: Multiplicando pelo valor do GB-s: 12.500 × US$ 0,0000166667 = US$ 0,2083 (cerca de US$ 0,21).   

Somando as duas partes (US$ 0,20 + US$ 0,2083), o custo total fica em aproximadamente US$ 0,41 (lembrando que, se estivéssemos dentro do plano gratuito mensal da AWS, que cobre até 1 milhão de requisições e 400 mil GB-s, o custo final seria zerado).   


### 5. Em que parte do Rota Vital uma função assim faria sentido, e em qual não faria?

No Rota Vital, uma função serverless faria bastante sentido em tarefas pontuais e acionadas por eventos — por exemplo, gerar a guia de transporte (ou um PDF dela) assim que um pedido de bolsa de sangue é aprovado, ou disparar alertas e notificações de emergência quando o estoque de algum tipo sanguíneo estiver baixo. Como essas ações acontecem sob demanda e têm picos irregulares, usar uma função evita pagar por um servidor ligado o tempo todo sem uso.  
 Por outro lado, não faria sentido usar uma função dessas para receber a telemetria contínua de localização (GPS) das ambulâncias e veículos em larga escala, onde vários veículos enviam dados a cada poucos segundos sem parar. Com um fluxo contínuo e muito intenso, o custo por invocação acabaria saindo mais caro do que manter um serviço dedicado rodando, além de exigir gerenciamento constante de conexões com o banco de dados.

## Uso de IA (Declaração conforme PO-CESAR-021)

* **Ferramenta utilizada:** Gemini (Google).

* **Finalidade:** Auxílio na interpretação dos requisitos do enunciado, correção de sintaxe de comandos no terminal Windows, revisão do código Python (`hello_world/app.py`) e do template AWS SAM (`template.yaml`), e estruturação da documentação deste `README.md`.

* **Como foi validado:** Todos os comandos, arquivos de configuração e trechos de código foram executados e testados manualmente no ambiente local (Docker Desktop + AWS SAM CLI), conferindo os logs de execução (`Init Duration`, `Duration`), os códigos de resposta HTTP (`201`, `400`, `502`), o comportamento da variável global e a exatidão dos cálculos financeiros apresentados.