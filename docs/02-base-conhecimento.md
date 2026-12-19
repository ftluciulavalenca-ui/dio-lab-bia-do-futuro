# Base de Conhecimento

## Dados Utilizados

Descreva se usou os arquivos da pasta `data`, por exemplo:

| Arquivo | Formato | Utilização no Agente |
|---------|---------|---------------------|
| `historico_atendimento.csv` | CSV | Contextualizar interações anteriores |
| `perfil_investidor.json` | JSON | Personalizar recomendações |
| `produtos_financeiros.json` | JSON | Sugerir produtos adequados ao perfil |
| `transacoes.csv` | CSV | Analisar padrão de gastos do cliente |

> [!TIP]
> **Quer um dataset mais robusto?** Você pode utilizar datasets públicos do [Hugging Face](https://huggingface.co/datasets) relacionados a finanças, desde que sejam adequados ao contexto do desafio.

---

## Adaptações nos Dados

> Você modificou ou expandiu os dados mockados? Descreva aqui.

Inicialmente, serão utilizados os dados disponibilizados no projeto, sem necessidade de expansão por datasets externos.

---

## Estratégia de Integração

### Como os dados são carregados?
> Descreva como seu agente acessa a base de conhecimento.

[ex: Os JSON/CSV são carregados no início da sessão e incluídos no contexto do prompt]

### Como os dados são usados no prompt?
> Os dados vão no system prompt? São consultados dinamicamente?

Os arquivos CSV e JSON serão carregados utilizando Python e Pandas. O agente consultará dinamicamente as informações relevantes para responder às solicitações dos usuários.

---

## Exemplo de Contexto Montado

> Mostre um exemplo de como os dados são formatados para o agente.

AGENTE: FinanIA
FUNÇÃO: Assistente Financeiro Inteligente

PERSONALIDADE:
Consultivo, educativo, proativo e confiável.

OBJETIVO:
Auxiliar usuários na organização financeira,
controle de despesas e planejamento financeiro.

REGRAS:
- Utilizar somente dados financeiros disponíveis.
- Não inventar valores ou transações.
- Não recomendar investimentos sem avaliar o perfil.
- Proteger informações pessoais.
- Informar quando não houver dados suficientes.
- Apresentar respostas claras e objetivas.

DADOS DO CLIENTE:
ID: 001
Perfil: Conservador
Renda mensal: R$ 4.000,00
Objetivo: Economizar R$ 500,00 por mês.

TRANSAÇÕES DO MÊS:
Moradia: R$ 1.200,00
Alimentação: R$ 850,00
Transporte: R$ 400,00
Lazer: R$ 350,00
Outros: R$ 300,00

TOTAL DE DESPESAS: R$ 3.100,00
SALDO DISPONÍVEL: R$ 900,00

PERGUNTA DO USUÁRIO:
"Como posso economizar R$ 500 por mês?"

INSTRUÇÃO:
Analise os dados financeiros apresentados
e forneça recomendações práticas e realistas.
💬 Exemplo de Resposta do FinanIA

Olá! 👋 Analisei suas informações financeiras.

Sua renda mensal é de R$ 4.000,00, enquanto suas despesas somam R$ 3.100,00.

Isso significa que você possui um saldo disponível estimado de R$ 900,00.

🎯 Boa notícia: Sua meta de economizar R$ 500,00 por mês é viável com base nos valores apresentados.

💡 Minha recomendação: Reserve R$ 500,00 assim que receber sua renda e acompanhe seus gastos durante o mês.

Dessa forma, você ainda terá R$ 400,00 de margem financeira, considerando que não existam outras despesas ou compromissos.

Podemos também analisar suas categorias de gastos para identificar novas oportunidades de economia.

✅ Como o contexto é construído?
O usuário envia uma pergunta.
O FinanIA identifica quais informações são necessárias.
O sistema consulta os arquivos CSV e JSON da pasta data.
Os dados relevantes são organizados e validados.
O contexto é enviado ao modelo de inteligência artificial.
O agente gera uma resposta personalizada.
