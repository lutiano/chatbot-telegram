# Chatbot de Clima no Telegram com n8n e Google Gemini

Projeto de automação desenvolvido para um desafio de pós-graduação em Automação e Inteligência Artificial. O chatbot recebe uma cidade brasileira pelo Telegram, consulta o clima atual na API OpenWeather e responde com a temperatura, a condição meteorológica e um emoji apropriado.

Ao receber o comando **`/start`**, o bot apresenta uma mensagem de boas-vindas com instruções de uso, exemplos de cidades e uma explicação do que será retornado.

O **Google Gemini é opcional**: por padrão, o workflow produz uma resposta determinística, sem depender de credenciais de IA ou de chamadas pagas ao modelo.

## Funcionalidades

- Recebimento de mensagens de texto por meio do **Telegram Trigger**.
- Mensagem de **boas-vindas ao comando `/start`**, com orientações, exemplos de consulta e formatação HTML no Telegram.
- Normalização da entrada (`Cidade,UF`): remoção de espaços excedentes, acentos e diferença entre maiúsculas e minúsculas, com inclusão do código `br`.
- Armazenamento da localização normalizada na variável **`queue`**.
- Consulta à API **OpenWeather** com temperatura em Celsius e descrições em português brasileiro.
- Arredondamento da temperatura e seleção de emoji conforme o ícone retornado pela API.
- Validação do status HTTP e dos campos essenciais da resposta.
- Resposta amigável no Telegram e tratamento de cidade não encontrada ou resposta inválida.
- Reescrita opcional da mensagem pelo **Google Gemini**, com validação do resultado e fallback em caso de falha.

## Tecnologias utilizadas

- **n8n** — orquestração do workflow (desenvolvido/testado na versão **2.31.6**).
- **Telegram Bot API** — entrada de mensagens e envio das respostas.
- **OpenWeather Current Weather API** — dados meteorológicos atuais.
- **JavaScript** — expressões e nós Code, incluindo o fallback.
- **Google Gemini** — melhoria opcional do texto.
- **Docker** e **ngrok** — utilizados no ambiente local de desenvolvimento; não são exigidos para importar o JSON, desde que exista uma instância n8n acessível por HTTPS para os webhooks.

## Arquivos de entrega

```text
chatbot-telegram/
├── workflow-chatbot-telegram.json
├── README.md
└── docker-compose.yml
```

O arquivo `docker-compose.yml` está incluído como **exemplo simplificado**, sem chaves, tokens, senhas, caminhos locais privados ou outros dados sensíveis. O arquivo `.env` deve ser criado somente no computador de quem executa o projeto e **não deve ser publicado**.

## Arquitetura do workflow

O arquivo atualizado contém **15 nós** e os seguintes caminhos de execução:

```text
Telegram Trigger
  └── Verifica Start [mensagem é /start?]
       ├── True
       │    └── Telegram - Boas-vindas [mensagem HTML de apresentação]
       └── False
            └── Edit Fields [cria queue]
                 └── HTTP Request [OpenWeather]
                      └── If [HTTP 200 e dados válidos?]
                           ├── False
                           │    └── Preparar Mensagem de Erro
                           │         └── Send a text message1
                           └── True
                                └── Edit Fields1 [cidade, temperatura, descrição, emoji]
                                     └── Preparar Mensagem de Sucesso
                                          └── Fallback - Mensagem Determinística
                                               └── IF - Usar Gemini?
                                                    ├── False ──> Send a text message
                                                    └── True
                                                         └── Message a model
                                                              ├── Sucesso ──┐
                                                              └── Erro ─────┤
                                                                           └── Validar Resposta Gemini
                                                                                └── Send a text message
```

> O nó **Verifica Start** separa o comando `/start` das consultas meteorológicas. A saída **True** envia as instruções pelo nó **Telegram - Boas-vindas**; a saída **False** mantém o fluxo de clima existente. O envio de sucesso é feito pelo mesmo nó `Send a text message`, tanto na rota determinística quanto após a validação do Gemini. O erro de consulta é enviado por `Send a text message1`.

### Mensagem de boas-vindas (`/start`)

Ao abrir a conversa com o bot e pressionar **Iniciar**, o Telegram envia o comando `/start`. O nó **Verifica Start** reconhece o comando e direciona a execução para **Telegram - Boas-vindas**, sem consultar a API OpenWeather.

A mensagem é enviada com **Parse Mode = HTML**, títulos em negrito, exemplos destacados e quebras de linha para facilitar a leitura. Ela explica que o usuário deve enviar `Cidade,UF` (por exemplo, `Porto Alegre,RS`, `São Paulo,SP` ou `Florianópolis,SC`) e que receberá a temperatura atual em °C, a condição do tempo e um emoji. Não é necessário acrescentar `,BR`, pois o workflow inclui o código do Brasil automaticamente.

Após as boas-vindas, cada mensagem com uma cidade segue normalmente pelo caminho **False** do nó **Verifica Start** até `Edit Fields`.

### Formatação da entrada

O primeiro nó `Edit Fields` cria `queue`. Exemplos:

| Mensagem recebida | Valor de `queue` |
|---|---|
| `Porto Alegre,RS` | `porto alegre,rs,br` |
| ` Guaíba , RS ` | `guaiba,rs,br` |
| `Canela,RS,BR` | `canela,rs,br` |

**Atenção:** `queue` é o nome da variável **interna do workflow**. No HTTP Request, o parâmetro de consulta exigido pela API OpenWeather chama-se **`q`** e recebe `{{ $json.queue }}`.

### Configuração da OpenWeather

Endpoint: `GET https://api.openweathermap.org/data/2.5/weather`

| Parâmetro HTTP | Valor |
|---|---|
| `q` | `{{ $json.queue }}` |
| `units` | `metric` |
| `lang` | `pt_br` |
| `appid` | `{{ $env.OPENWEATHER_API_KEY }}` |

O HTTP Request foi configurado para retornar o corpo e o status da resposta mesmo em erros da API. O nó `If` exige **HTTP 200**, temperatura numérica (`body.main.temp`) e nome da cidade (`body.name`).

## Pré-requisitos

1. Uma instância do **n8n** com acesso à internet.
2. Uma conta do **Telegram** e um bot criado pelo [BotFather](https://t.me/BotFather).
3. Uma chave da API gratuita do [OpenWeather](https://openweathermap.org/api).
4. Um **endereço HTTPS público** apontando para os webhooks do n8n (por exemplo, um domínio com proxy reverso ou um túnel ngrok). `localhost` sozinho não atende aos webhooks do Telegram.
5. **Opcional:** uma API key do [Google AI Studio](https://aistudio.google.com/) para ativar o Gemini.

## Variáveis e credenciais

| Nome esperado | Obrigatório? | Como é utilizado |
|---|---|---|
| `OPENWEATHER_API_KEY` | **Sim** | Variável de ambiente lida pelo nó HTTP Request via `$env.OPENWEATHER_API_KEY`. |
| `TELEGRAM_BOT_TOKEN` | **Sim**, como segredo do bot | Token obtido no BotFather e informado no campo **Access Token** de uma credencial **Telegram API** do n8n. **O workflow não lê** `$env.TELEGRAM_BOT_TOKEN`. |
| Chave da API Gemini | Não | Inserida na credencial **Google Gemini(PaLM) API** do n8n, apenas se a IA for habilitada. |

Na configuração usada neste projeto, o acesso a `$env` é permitido mediante:

```dotenv
N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```

**Cuidado de segurança:** essa opção permite que expressões e nós Code acessem variáveis de ambiente, inclusive possíveis segredos. Utilize uma instância confiável, controle quem pode editar workflows e não exponha o painel n8n desnecessariamente. Em instalações com workers, forneça `OPENWEATHER_API_KEY` e a configuração de acesso a ambiente também ao processo que executa os nós.

## Preparação do ambiente com Docker Compose (opcional)

O repositório inclui um **`docker-compose.yml` de exemplo**, que sobe apenas dois serviços: **n8n 2.31.6** e **ngrok**. Para simplificar a reprodução, o n8n utiliza seu banco **SQLite interno** e um volume Docker nomeado (`n8n_data`) para persistência, sem PostgreSQL, Redis, worker ou arquivos de configuração particulares da máquina de desenvolvimento.

> Se você já tem uma instância n8n funcionando com webhook HTTPS público, **não precisa executar este Compose**: siga diretamente para **Importar o workflow no n8n**. O exemplo é destinado a um ambiente local separado; evite executá-lo junto de outra instância que já esteja utilizando a porta 5678.

### 1. Preparar o `.env` local

Na mesma pasta que contém `docker-compose.yml`, crie um arquivo **`.env`** com as seguintes variáveis (os valores abaixo são apenas marcadores de exemplo):

```dotenv
OPENWEATHER_API_KEY=SUA_CHAVE_OPENWEATHER
NGROK_AUTHTOKEN=SEU_TOKEN_NGROK
NGROK_DOMAIN=SEU_DOMINIO_RESERVADO.ngrok-free.app
N8N_ENCRYPTION_KEY=SUA_CHAVE_ALEATORIA_FORTE_E_PERSISTENTE
```

- **`OPENWEATHER_API_KEY`:** chave válida da OpenWeather, usada no HTTP Request do chatbot.
- **`NGROK_AUTHTOKEN`:** token da conta ngrok, obtido no painel da plataforma.
- **`NGROK_DOMAIN`:** domínio HTTPS público **reservado/configurado na sua conta ngrok**, informado **sem `https://` e sem barra final**. O domínio deve corresponder ao túnel que será iniciado pelo Compose.
- **`N8N_ENCRYPTION_KEY`:** chave aleatória longa, gerada por você, usada pelo n8n para criptografar credenciais. Guarde-a e **não a altere** ao reiniciar uma instância que já possua credenciais cadastradas.

O `docker-compose.yml` fornece automaticamente ao n8n os valores `WEBHOOK_URL=https://${NGROK_DOMAIN}/`, `N8N_EDITOR_BASE_URL`, `N8N_PROXY_HOPS=1` e `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`. **Não é necessário duplicá-los no `.env`.** A última configuração permite a expressão `$env.OPENWEATHER_API_KEY` utilizada pelo workflow, mas exige que o acesso de edição ao n8n seja restrito.

**Nunca publique o `.env`** no GitHub. É recomendável ignorá-lo com `.gitignore` e conferir o conteúdo do repositório antes de enviar os arquivos. O token `TELEGRAM_BOT_TOKEN` não precisa constar no `.env` deste exemplo: ele é inserido na credencial **Telegram API**, dentro do n8n.

### 2. Validar e iniciar os contêineres

Instale o Docker com suporte a Docker Compose. No terminal, dentro da pasta dos arquivos, execute:

```bash
docker compose config -q
docker compose up -d
```

O primeiro comando verifica a configuração e a presença das variáveis obrigatórias; o segundo inicia os serviços. Para conferir o estado e inspecionar falhas de inicialização:

```bash
docker compose ps
docker compose logs --tail=100 n8n ngrok
```

### 3. Acessar o n8n e configurar o chatbot

1. Acesse **`http://localhost:5678`** no computador onde o Docker está rodando e conclua o cadastro inicial do n8n.
2. Verifique que o contêiner do **ngrok** está em execução e que o domínio público corresponde ao valor de `NGROK_DOMAIN`. O Telegram exige HTTPS acessível externamente para entregar os eventos ao webhook.
3. Importe o arquivo `workflow-chatbot-telegram.json` seguindo a seção seguinte.
4. Crie a credencial **Telegram API**, informando o token obtido com o BotFather, e selecione-a nos quatro nós Telegram.
5. Publique/ative o workflow e teste `/start`, uma cidade válida e uma cidade inexistente.

Se você alterar o domínio ngrok, atualize `NGROK_DOMAIN` no `.env` e recrie os contêineres com `docker compose up -d` para atualizar o webhook. Use um domínio reservado/estável sempre que possível.

**Observações de segurança:** o túnel ngrok também pode disponibilizar o painel n8n externamente. Proteja o acesso com a autenticação do n8n e não compartilhe as credenciais. Este Compose é um **exemplo para estudo e reprodução local**, não uma configuração de produção endurecida.

## Importar o workflow no n8n

1. Baixe o arquivo `workflow-chatbot-telegram.json` deste repositório.
2. Abra sua instância do n8n e crie um **novo workflow**.
3. No menu do editor (`...`), selecione **Import from File**.
4. Selecione `workflow-chatbot-telegram.json`.
5. Confirme a importação dos **15 nós** e de suas conexões, incluindo **Verifica Start** e **Telegram - Boas-vindas**.
6. Configure as credenciais do Telegram em **Telegram Trigger**, **Telegram - Boas-vindas**, **Send a text message** e **Send a text message1**.
7. Confirme que `OPENWEATHER_API_KEY` está disponível para o processo n8n que executa o HTTP Request.
8. Abra **Fallback - Mensagem Determinística** e mantenha `usarGemini: false` para o primeiro teste.
9. Salve e **publique/ative** o workflow para que o Telegram Trigger receba mensagens em produção.

Não é necessário cadastrar credenciais Gemini para utilizar o caminho determinístico.

### Configurar o bot e o token do Telegram

1. No Telegram, abra o [@BotFather](https://t.me/BotFather) e execute `/newbot`.
2. Escolha o nome e o nome de usuário do bot; copie o token retornado.
3. No n8n, crie uma credencial do tipo **Telegram API** e cole o token no campo **Access Token**.
4. Selecione essa credencial nos **quatro nós Telegram** mencionados acima.
5. Verifique se o n8n está acessível por uma URL pública HTTPS e se o workflow está publicado/ativo.
6. No Telegram, abra a conversa com o bot e envie `/start` para receber a mensagem de boas-vindas e as instruções de uso. Depois, envie uma cidade para teste.

**Importante:** mantenha apenas um webhook ativo por bot. Ao testar uma cópia do workflow na mesma instância, desative a versão anterior ou utilize outro bot/token para evitar conflitos de registro.

## Como usar e testar

Ao iniciar a conversa, envie **`/start`** (ou pressione **Iniciar**) para receber a mensagem de boas-vindas com instruções e exemplos. Em seguida, envie ao bot uma mensagem de texto contendo a cidade e a sigla do estado, separadas por vírgula. O workflow também normaliza entradas que já terminam em `,BR`.

### Cenários de teste

| Mensagem | Resultado esperado |
|---|---|
| `/start` | Mensagem de boas-vindas formatada em HTML, com instruções e exemplos, sem chamar a OpenWeather. |
| `Porto Alegre,RS` | Emoji + nome da cidade, temperatura atual arredondada e condição climática. |
| `Guaíba,RS` | Mensagem equivalente, com os dados atuais obtidos da API. |
| `Canela,RS` | Mensagem equivalente, com os dados atuais obtidos da API. |
| `CidadeErro,Bb` | Mensagem literal de erro abaixo. |

**Exemplo ilustrativo de sucesso** (a temperatura e o clima variam conforme a consulta):

```text
🌤️ A temperatura em Belo Horizonte é de 25°C. Parcialmente nublado.
```

**Resposta de erro implementada no workflow:**

```text
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

Se a API retornar um status diferente de 200 ou os campos essenciais estiverem ausentes, o fluxo envia a mensagem de erro. O texto de erro é padronizado e não distingue cidade inexistente de outras falhas da consulta (como uma chave de API inválida).

## Gemini opcional e fallback determinístico

### Funcionamento padrão — sem Gemini

O nó **Fallback - Mensagem Determinística** (Code) cria uma mensagem com os campos `icone`, `cidade`, `temperatura` e `descricao` e define:

```javascript
usarGemini: false
```

O nó **IF - Usar Gemini?** direciona a execução diretamente ao envio via Telegram. Assim, **o nó Gemini não é executado e não precisa de credencial**.

### Como habilitar o Gemini

1. Obtenha uma API key no [Google AI Studio](https://aistudio.google.com/).
2. No n8n, abra o nó **Message a model** e configure sua credencial **Google Gemini(PaLM) API**.
3. Verifique se o modelo selecionado no nó está disponível para sua chave e, se necessário, escolha outro modelo compatível.
4. Abra o nó **Fallback - Mensagem Determinística** e, no campo **JavaScript Code**, localize a propriedade `usarGemini` no objeto retornado pelo código. Altere **`usarGemini: false` para `usarGemini: true`**, mantendo os demais campos e a lógica do nó sem mudanças. Essa alteração ativa o caminho **True** do nó **IF - Usar Gemini?** e encaminha a mensagem para o nó **Message a model**.
5. Salve o workflow e faça um novo teste no Telegram.

O prompt solicita texto em **português brasileiro**, sem dados inventados, em JSON no formato:

```json
{"message":"Mensagem meteorológica amigável","ok":true}
```

O modelo recebe os dados já consultados na OpenWeather; não deve alterar a cidade nem a temperatura. A configuração de temperatura do modelo **não foi fixada no JSON entregue**; se a versão do nó oferecer esse ajuste, pode-se utilizar um valor baixo (por exemplo, `0.1`).

### O que acontece quando o Gemini falha?

O nó **Message a model** está configurado com tentativas adicionais e saída de erro. Tanto o resultado de sucesso quanto o de erro seguem para **Validar Resposta Gemini** (Code). Esse nó utiliza o texto da IA **somente quando** há JSON válido, `ok: true`, mensagem não vazia e presença do nome da cidade e da temperatura esperada. Caso contrário, mantém a mensagem determinística calculada previamente.

Para garantir a avaliação sem IA, **deixe `usarGemini: false` no arquivo publicado**.

## Solução de problemas

| Sintoma | O que verificar |
|---|---|
| O bot não responde | Workflow publicado/ativo, Telegram Trigger com credencial correta, HTTPS público e webhook sem conflito com outro workflow. |
| O comando `/start` retorna erro de cidade | Confira se `Verifica Start` está entre `Telegram Trigger` e `Edit Fields`, com **True** conectado a `Telegram - Boas-vindas` e **False** conectado a `Edit Fields`. |
| HTTP 401 na OpenWeather | Chave `OPENWEATHER_API_KEY` válida, ativa e disponível no processo n8n/worker. |
| `$env` indisponível | Configuração `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` e reinicialização dos contêineres após a alteração. |
| Resposta de cidade não encontrada para qualquer entrada | Consulta à API, formato `Cidade,UF`, chave e status retornado pelo HTTP Request. |
| Gemini com erro de autenticação ou modelo | Credencial, modelo suportado e limites da API; use `usarGemini: false` para manter o chatbot funcional. |
| O bot para após mudar o endereço do ngrok | Atualize a URL HTTPS pública configurada no n8n, reinicie quando necessário e reative o webhook. |

**Limitação:** em cidades brasileiras com nomes iguais em estados diferentes, a busca textual da OpenWeather pode não resolver a ambiguidade exatamente como se espera. O projeto utiliza o endpoint de clima atual solicitado pelo desafio, sem geocodificação complementar.

## Segurança e publicação

- **Não publique** arquivos `.env`, tokens do BotFather, chaves da OpenWeather/Gemini, senhas de banco de dados, volumes persistentes ou backups privados.
- O `workflow-chatbot-telegram.json` utiliza uma **referência de ambiente** para a OpenWeather e **credenciais do n8n** para Telegram/Gemini; nenhum valor secreto deve ser embutido no JSON exportado.
- Antes de publicar, revise também o `docker-compose.yml` incluído, prints, logs e histórico do terminal para evitar divulgação de segredos.
- Use credenciais próprias ao importar. O nó Gemini foi projetado para permanecer sem configuração na versão padrão.
- Em ambientes compartilhados, considere restringir o acesso de editores às variáveis de ambiente e proteger o painel n8n.

## Referências

- [Documentação oficial do n8n](https://docs.n8n.io/)
- [Credenciais Telegram no n8n](https://docs.n8n.io/integrations/builtin/credentials/telegram/)
- [Telegram Trigger no n8n](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.telegramtrigger/)
- [Configuração de webhooks com proxy no n8n](https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/)
- [Variáveis de segurança do n8n](https://docs.n8n.io/hosting/configuration/environment-variables/security/)
- [OpenWeather Current Weather API](https://openweathermap.org/current)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google AI Studio](https://aistudio.google.com/)

---

**Projeto acadêmico:** chatbot meteorológico para o Telegram, com execução padrão determinística e melhoria de texto opcional pelo Gemini.
