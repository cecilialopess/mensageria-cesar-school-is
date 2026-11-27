# Atividade individual 2 — Mensageria

Infraestrutura de Software · ADS · CESAR School · 2026.2

Comunicação assíncrona com fila compatível com o **Amazon SQS**, um produtor publicando
pedidos de guia de transporte do **Rota Vital** e consumidores retirando, processando e
confirmando as mensagens localmente.

**Caminho escolhido: A (ElasticMQ local)** — sem conta em provedor e sem cartão de crédito.
Todas as execuções foram feitas localmente com **ElasticMQ 1.7.1** em Docker, **AWS CLI v2**
e **Python 3.12 + boto3**, em macOS (Apple Silicon).

---

## Estrutura do repositório

```
atividade-mensageria/
├── consumidor.py        # lê da fila, processa a guia e só apaga após sucesso
├── produtor.py          # publica 20 pedidos válidos (R-001..R-020) e 1 inválido
├── requirements.txt     # dependência boto3
├── .gitignore
├── evidencias/          # prints reais do Terminal (.png) e saídas brutas (.txt)
└── README.md
```

## Ambiente usado

| Item | Versão |
|---|---|
| ElasticMQ | `softwaremill/elasticmq-native:latest` (ElasticMQ 1.7.1, arm64) |
| Docker | 29.5.3 (Docker Desktop) |
| AWS CLI | 2.42.4 (`brew install awscli`) |
| Python | 3.12.13 (ambiente virtual `.venv`) |
| `boto3` | 1.44.12 |

---

## Como rodar

Pré-requisitos: Docker em execução, AWS CLI v2 (`aws --version`) e Python 3.12.

### 1. Instalar a dependência Python

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Subir o ElasticMQ (Terminal 1)

```bash
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```

O servidor SQS local sobe em `http://localhost:9324`.

### 3. Criar a fila `guias` com `VisibilityTimeout=15` (Terminal 2)

O ElasticMQ aceita qualquer credencial, mas a AWS CLI exige que as variáveis existam:

```bash
export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 \
  --endpoint-url http://localhost:9324
```

Para confirmar os atributos criados:

```bash
aws sqs get-queue-attributes \
  --queue-url http://localhost:9324/000000000000/guias \
  --attribute-names VisibilityTimeout QueueArn \
  --endpoint-url http://localhost:9324
```

### 4. Testar com 1 consumidor e o produtor (Passo 5.1)

No Terminal 2 (com `.venv` ativo), suba o consumidor:

```bash
python consumidor.py
```

Em outro terminal (Terminal 3, também com `.venv` ativo), rode o produtor:

```bash
python produtor.py
```

O consumidor processa as 20 guias (`G-R-001` a `G-R-020`) e a mensagem inválida (sem
`requisicaoId`) falha e volta para a fila a cada 15 segundos com `ApproximateReceiveCount`
subindo (`1`, `2`, `3`, ...).

### 5. Testar com 2 consumidores (Passo 5.2)

Pare o consumidor e reinicie o ElasticMQ (para começar com a fila limpa), recrie a fila
`guias`, abra **dois terminais** rodando `python consumidor.py` (cada um imprime o seu PID)
e execute `python produtor.py` em um terceiro terminal.

---

## Evidências

Em `evidencias/` estão os prints reais do Terminal (`.png`) e as saídas em texto (`.txt`)
de cada passo:

| Arquivo | O que mostra |
|---|---|
| `01-elasticmq` | ElasticMQ 1.7.1 subindo no Docker e escutando em `http://localhost:9324` |
| `02-criar-fila` | Criação da fila `guias` com `VisibilityTimeout=15` e conferência dos atributos |
| `03-produtor` | Execução de `produtor.py` publicando `21 mensagens enviadas` |
| `04-um-consumidor-reentrega` | 1 consumidor (PID `96291`) gerando as 20 guias e a mensagem inválida reaparecendo com `ApproximateReceiveCount` `1`, `2` e `3` |
| `05-consumidor-1` | Consumidor 1 (PID `96967`) no teste concorrente: 8 guias + tentativas `1` e `2` da mensagem inválida |
| `06-consumidor-2` | Consumidor 2 (PID `96969`) no teste concorrente: 12 guias + tentativa `3` da mensagem inválida |

### Resumo das execuções observadas

**Teste com 1 consumidor (PID `96291`):**
- Todas as 20 guias (`G-R-001` a `G-R-020`) foram processadas e removidas da fila.
- A 21ª mensagem (inválida, sem `requisicaoId`) lançou `ValueError`, não foi apagada e
  reapareceu a cada ~15 s com `ApproximateReceiveCount` = `'1'`, `'2'` e `'3'`.

**Teste com 2 consumidores simultâneos:**

| Consumidor | PID | Quantidade de guias | Guias processadas | Tentativas da mensagem inválida |
|---|---|---|---|---|
| Consumidor 1 | `96967` | 8 | `G-R-001`, `G-R-003`, `G-R-004`, `G-R-005`, `G-R-011`, `G-R-012`, `G-R-013`, `G-R-020` | `ApproximateReceiveCount`: `'1'`, `'2'` |
| Consumidor 2 | `96969` | 12 | `G-R-002`, `G-R-006`, `G-R-007`, `G-R-008`, `G-R-009`, `G-R-010`, `G-R-014`, `G-R-015`, `G-R-016`, `G-R-017`, `G-R-018`, `G-R-019` | `ApproximateReceiveCount`: `'3'` |
| **Total** | — | **20** | Todas as 20 guias únicas entregues (sem perdas) | 3 tentativas alternando entre os dois processos |

---

## Perguntas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?

Porque no SQS o `delete_message` funciona como a **confirmação (ack)** de que o trabalho foi
concluído com sucesso. Enquanto o consumidor está executando `processar(pedido)`, a mensagem
continua armazenada na fila (apenas oculta durante o *visibility timeout*). Só depois que
`processar()` termina sem erro é que o consumidor chama `delete_message` usando o
`ReceiptHandle`.

Se o consumidor apagasse a mensagem **antes** de processar e ocorresse uma falha — um erro no
código, uma exceção por dado inválido, uma queda de rede com o banco ou o processo morrer por
falta de memória — **a mensagem seria perdida definitivamente**, sem chance de reprocessamento
e sem que o produtor soubesse. No experimento, isso ficou explícito com a 21ª mensagem: como
`processar()` lançou `ValueError("mensagem sem requisicaoId")` antes de chegar ao
`delete_message`, a fila preservou a mensagem e a devolveu automaticamente após 15 segundos.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?

Na execução com dois consumidores simultâneos, as 20 guias válidas se dividiram em blocos
intercalados entre os dois processos: o **Consumidor 1 (PID `96967`)** processou **8 guias**
(`G-R-001`, `G-R-003`–`005`, `G-R-011`–`013`, `G-R-020`) e o **Consumidor 2 (PID `96969`)**
processou **12 guias** (`G-R-002`, `G-R-006`–`010`, `G-R-014`–`019`). Todas as 20 foram
emitidas, mas **a ordem global não foi mantida**: os dois processos puxavam lotes em paralelo
(`MaxNumberOfMessages=10`) e terminavam de forma independente — por exemplo, `G-R-002` ficou
com um processo enquanto `G-R-003`–`005` já estavam no outro, e `G-R-020` saiu no PID `96967`
enquanto `G-R-014`–`019` estavam no PID `96969`. Até a mensagem inválida mudou de consumidor
na 3ª tentativa (foi do PID `96967` para o PID `96969`).

A documentação oficial do Amazon SQS deixa claro que **filas padrão (Standard queues)**
oferecem apenas **ordenação por melhor esforço (*best-effort ordering*)**: o serviço tenta
entregar as mensagens na mesma ordem em que foram enviadas, mas **não garante** isso —
ocasionalmente mensagens podem chegar fora de ordem, especialmente com múltiplos consumidores
e distribuição interna em vários servidores. Quando a ordem estrita é requisito de negócio, o
SQS oferece as **filas FIFO** (com sufixo `.fifo` e `MessageGroupId`), que garantem ordem e
processamento *exactly-once*, ao custo de menor vazão e maior preço.

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?

A garantia **pelo menos uma vez (*at-least-once delivery*)** significa que a fila nunca perde
uma mensagem confirmada, mas pode entregá-la mais de uma vez — tanto por arquitetura
distribuída da fila padrão quanto se um consumidor demorar mais que o `VisibilityTimeout` ou
cair logo depois de gravar no banco e antes de chamar `delete_message`.

Isso exige que o consumidor seja **idempotente**: processar a mesma mensagem uma, duas ou dez
vezes deve produzir exatamente o mesmo estado final, sem duplicar guias, reservar bolsas duas
vezes ou enviar notificações repetidas.

No consumidor do Rota Vital, eu garantiria idempotência com três medidas combinadas:

1. **Chave de idempotência baseada no negócio (`requisicaoId`):** usar `requisicaoId` como
   chave primária ou índice `UNIQUE` na tabela de guias (ex.: `INSERT INTO guias (...) VALUES
   (...) ON CONFLICT (requisicaoId) DO NOTHING` no PostgreSQL, ou `PutItem` com
   `ConditionExpression="attribute_not_exists(requisicaoId)"` no DynamoDB).
2. **Identificador determinístico da guia:** o próprio código já deriva o número da guia de
   forma determinística (`"G-" + requisicaoId`), evitando gerar dois códigos diferentes para a
   mesma requisição.
3. **Tratamento seguro de duplicata:** se a escrita condicional indicar que a guia para aquele
   `requisicaoId` já existe, o consumidor trata a duplicata como sucesso (não gera efeitos
   colaterais novamente) e chama `delete_message` para remover a cópia da fila.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?

O **visibility timeout** é a janela de tempo em que uma mensagem entregue a um consumidor fica
**invisível** para outros consumidores enquanto está sendo processada. Ele evita que dois
consumidores trabalhem no mesmo pedido ao mesmo tempo. Se o consumidor terminar e chamar
`delete_message` dentro desse prazo, a mensagem é excluída; se o prazo expirar sem o delete,
a fila assume que o processamento falhou ou travou e torna a mensagem visível novamente.

Na prática, com `VisibilityTimeout=15`, vimos exatamente esse ciclo com a mensagem inválida
(`{"hospital": "H-Recife"}`, sem `requisicaoId`):

- Ao ser recebida na 1ª vez, `processar()` levantou `ValueError`, o `delete_message` não foi
  executado e a mensagem desapareceu da fila por 15 segundos.
- Passados 15 segundos, ela voltou a ficar visível e foi entregue de novo com
  `ApproximateReceiveCount: '2'`.
- Depois de mais 15 segundos, voltou uma 3ª vez com `ApproximateReceiveCount: '3'` — e no
  teste com dois consumidores, nessa 3ª entrega acabou sendo pega pelo outro processo
  (PID `96969`, depois das tentativas 1 e 2 no PID `96967`).

Sem um limite de tentativas, uma mensagem malformada (chamada de *poison pill*) fica nesse
ciclo **para sempre**, consumindo CPU, gerando ruído nos logs e atrasando a fila. É para isso
que serve a **DLQ (*Dead-Letter Queue*, fila de mensagens mortas)**: configurando uma
`RedrivePolicy` com `maxReceiveCount` (por exemplo, `3`), assim que a mensagem excede 3
tentativas sem sucesso o próprio SQS a move automaticamente para a DLQ. Lá ela fica isolada
sem travar o fluxo normal, permitindo que a equipe inspecione o erro, corrija o bug ou o
payload e depois faça o reprocessamento (*redrive*) se fizer sentido.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?

Na arquitetura **síncrona** (como a API HTTP da Atividade 1), o sistema do hospital envia um
`POST /guias` e fica aguardando a conexão aberta até o serviço de guias processar tudo e
responder `201 Created` com a guia pronta. Na arquitetura **assíncrona com fila**, a API só
valida minimamente o pedido, publica a mensagem na fila SQS e responde imediatamente `202
Accepted`; os consumidores processam a emissão em segundo plano.

**O que se ganha com a fila (assíncrono):**
- **Desacoplamento temporal e disponibilidade:** se o serviço emissor de guias cair, estiver
  em deploy ou ficar lento, o hospital continua conseguindo registrar pedidos — eles ficam
  guardados na fila e são processados assim que os consumidores voltarem.
- **Absorção de picos (*load leveling*):** em uma emergência com dezenas de requisições de
  bolsas ao mesmo tempo, a fila absorve o pico sem derrubar o banco ou o serviço emissor.
- **Escalabilidade horizontal simples:** basta subir mais instâncias de `consumidor.py` (como
  fizemos com 2 consumidores) para dividir o backlog sem alterar o produtor.
- **Retry automático e isolamento de falhas:** erros temporários são retentados via
  *visibility timeout*, e pedidos corrompidos podem ir para a DLQ sem perder a rastreabilidade.

**O que se perde (trade-offs):**
- **Ausência de resposta imediata:** o hospital não recebe o documento/número da guia na
  mesma chamada HTTP; é preciso outro mecanismo para entregar o resultado (webhook, polling
  de status, WebSocket ou notificação).
- **Consistência eventual e latência de ponta a ponta:** existe um atraso entre o pedido ser
  aceito e a guia efetivamente existir no sistema.
- **Mais complexidade operacional:** o consumidor precisa ser idempotente, a equipe precisa
  calibrar `VisibilityTimeout`, configurar DLQ, criar alarmes para tamanho/idade da fila e
  lidar com rastreamento distribuído entre produtor e consumidor.

No Rota Vital, faz sentido usar **síncrono** quando o operador precisa do número da guia na
tela no mesmo segundo (operação rápida de milissegundos) e **assíncrono com fila** para tudo
que envolve etapas externas, picos ou trabalho mais demorado — como gerar PDF da guia,
notificar hemocentros/motoristas, atualizar painéis e recalcular rotas.

---

## Uso de IA

Conforme a PO-CESAR-021, declaro o uso de IA nesta atividade.

**Ferramenta:** OpenBot (com modelo Gemini) rodando localmente no computador.

**Finalidade:**
1. Configurar o ambiente local — instalação da AWS CLI v2, criação do ambiente virtual Python
   3.12 com `boto3`, download da imagem Docker do ElasticMQ e estruturação dos arquivos
   `consumidor.py` e `produtor.py` conforme o enunciado.
2. Executar os cenários práticos (ElasticMQ, criação da fila com `VisibilityTimeout=15`, teste
   com 1 consumidor e teste com 2 consumidores) no Terminal do macOS com captura das
   evidências em `evidencias/`.
3. Apoiar na revisão e organização do `README.md`, das tabelas de medições e das cinco
   respostas conceituais.

**Como validei:**
- **Executei e conferi todas as saídas reais:** os prints em `evidencias/*.png` são capturas
  reais de janelas do Terminal no macOS rodando o ElasticMQ, a AWS CLI e os scripts Python,
  e cada PID, guia gerada (`G-R-001` a `G-R-020`) e `ApproximateReceiveCount` citado no
  README foi conferido diretamente contra os arquivos em `evidencias/*.txt` e `.png`.
- **Verifiquei o comportamento real da divisão e da reentrega:** confirmei que na execução
  com dois consumidores (PIDs `96967` e `96969`) as 20 guias somam exatamente 8 + 12 sem
  perdas, fora de ordem sequencial, e que a mensagem inválida reapareceu a cada 15 segundos
  inclusive alternando de consumidor.
- **Conferi os conceitos na documentação oficial do Amazon SQS** (*Standard queues*,
  *Visibility timeout* e *Dead-letter queues* — `docs.aws.amazon.com/AWSSimpleQueueService`).
- **Li e entendi todo o código** de `consumidor.py` e `produtor.py`, sabendo explicar o papel
  de `MaxNumberOfMessages`, `WaitTimeSeconds` (long polling), `VisibilityTimeout`,
  `ReceiptHandle` e `ApproximateReceiveCount`.
