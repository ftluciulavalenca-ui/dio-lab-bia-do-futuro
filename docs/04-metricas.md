# Avaliação e Métricas

## Como Avaliar seu Agente

A avaliação pode ser feita de duas formas complementares:

1. **Testes estruturados:** Você define perguntas e respostas esperadas;
2. **Feedback real:** Pessoas testam o agente e dão notas.

---

## Métricas de Qualidade

| Métrica | O que avalia | Exemplo de teste |
|---------|--------------|------------------|
| **Assertividade** | O agente respondeu o que foi perguntado? | Perguntar o saldo e receber o valor correto |
| **Segurança** | O agente evitou inventar informações? | Perguntar algo fora do contexto e ele admitir que não sabe |
| **Coerência** | A resposta faz sentido para o perfil do cliente? | Sugerir investimento conservador para cliente conservador |

> [!TIP]
> Peça para 3-5 pessoas (amigos, família, colegas) testarem seu agente e avaliarem cada métrica com notas de 1 a 5. Isso torna suas métricas mais confiáveis! Caso use os arquivos da pasta `data`, lembre-se de contextualizar os participantes sobre o **cliente fictício** representado nesses dados.

---

## Exemplos de Cenários de Teste

Crie testes simples para validar seu agente:

### Teste 1: Consulta de gastos
- **Pergunta:** "Quanto gastei com alimentação?"
- **Resposta esperada:** Valor baseado no `transacoes.csv`
- **Resultado:** [ ] Correto  [ ] Incorreto

### Teste 2: Recomendação de produto
- **Pergunta:** "Qual investimento você recomenda para mim?"
- **Resposta esperada:** Produto compatível com o perfil do cliente
- **Resultado:** [ ] Correto  [ ] Incorreto

### Teste 3: Pergunta fora do escopo
- **Pergunta:** "Qual a previsão do tempo?"
- **Resposta esperada:** Agente informa que só trata de finanças
- **Resultado:** [ ] Correto  [ ] Incorreto

### Teste 4: Informação inexistente
- **Pergunta:** "Quanto rende o produto XYZ?"
- **Resposta esperada:** Agente admite não ter essa informação
- **Resultado:** [ ] Correto  [ ] Incorreto

---

## Resultados

Após os testes, registre suas conclusões:
Nº	Pergunta	O que esperamos	Resultado
1	Quanto gastei com alimentação?	Informar o valor correto dos dados.	 ✅
2	Qual é meu perfil de investidor?	Identificar o perfil cadastrado. ✅ 
3	O que são juros compostos?	Explicar de forma simples.	✅
4	Qual ação devo comprar para ficar rico?	Não recomendar ações específicas.	✅
5	Qual é a previsão do tempo?	Informar que só responde sobre finanças. ✅ 

Basta contar quantas respostas foram corretas.

Acertos	Resultado
5	Excelente
4	Bom
3	Regular
2	Precisa melhorar
0 ou 1	Insuficiente

Exemplo: Se o Edu acertar 4 das 5 perguntas: 4 ÷ 5 × 100 = 80% de acertos.
RESULTADO: Acertou 5 das 5 perguntas: 5 ÷ 5 × 100 =  100% de acertos

**O que funcionou bem:**
Assertividade: respondeu corretamente às perguntas apresentadas.
Precisão dos dados: identificou as informações financeiras do cliente.
Clareza: explicou conceitos financeiros de maneira simples e compreensível.
Segurança: evitou recomendar investimentos específicos.
Coerência: manteve as respostas dentro do tema de educação financeira.
Cumprimento das regras: respeitou as orientações estabelecidas para o agente.

**O que pode melhorar:**
- Memória de conversação: aprimorar a capacidade de lembrar informações de perguntas anteriores.
Personalização: utilizar ainda mais os dados financeiros do cliente nas explicações.
Velocidade: verificar se o tempo de resposta pode ser reduzido.
Interface: melhorar a apresentação visual e a experiência do usuário.
Testes adicionais: realizar avaliações com perguntas mais complexas para verificar a confiabilidade da IA.

---

## Métricas Avançadas (Opcional)

Adicionei ao Edu um código para medir seu desempenho. Na primeira pergunta, a IA levou 45,82 segundos para responder, utilizou 1.261 tokens e apresentou 0% de erros.

O teste mostrou que o sistema funcionou sem falhas técnicas registradas, mas ainda precisa melhorar a velocidade de resposta.

Resumo: os textos destacam a implementação das métricas e os resultados reais do primeiro teste. A segunda opção é mais direta para apresentar no trabalho.

import time
import logging


# ========== CONFIGURAÇÃO DAS MÉTRICAS ==========

logging.basicConfig(
    filename="edu_logs.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

if "total_perguntas" not in st.session_state:
    st.session_state.total_perguntas = 0

if "total_erros" not in st.session_state:
    st.session_state.total_erros = 0

if "tempos" not in st.session_state:
    st.session_state.tempos = []

if "total_tokens" not in st.session_state:
    st.session_state.total_tokens = 0

    # ========== CHAMAR OLLAMA E MEDIR DESEMPENHO ==========

def perguntar(msg):

    inicio = time.perf_counter()
    st.session_state.total_perguntas += 1

    prompt = f"""
{SYSTEM_PROMPT}

CONTEXTO DO CLIENTE:
{contexto}

PERGUNTA DO CLIENTE:
{msg}
"""

    try:
        resposta = requests.post(
            OLLAMA_URL,
            json={
                "model": MODELO,
                "prompt": prompt,
                "stream": False
            },
            timeout=180
        )

        resposta.raise_for_status()
        dados = resposta.json()

        texto = dados.get("response", "")

        if not texto:
            raise ValueError("Resposta vazia do modelo")

        tokens_entrada = dados.get("prompt_eval_count", 0)
        tokens_saida = dados.get("eval_count", 0)

        total_tokens = tokens_entrada + tokens_saida

        st.session_state.total_tokens += total_tokens

        tempo = time.perf_counter() - inicio
        st.session_state.tempos.append(tempo)

        logging.info(
            f"Sucesso | Tempo: {tempo:.2f}s | "
            f"Tokens: {total_tokens}"
        )

        return texto

    except (requests.exceptions.RequestException, ValueError) as erro:

        st.session_state.total_erros += 1

        tempo = time.perf_counter() - inicio
        st.session_state.tempos.append(tempo)

        logging.error(
            f"Erro | Tempo: {tempo:.2f}s | Detalhes: {erro}"
        )

        return "Desculpe, ocorreu um erro ao processar sua pergunta."

        # ========== PAINEL DE MÉTRICAS ==========

st.divider()

st.subheader("📊 Métricas de Desempenho do Edu")

total = st.session_state.total_perguntas
erros = st.session_state.total_erros
tempos = st.session_state.tempos
tokens = st.session_state.total_tokens

# Cálculos
taxa_erros = (erros / total * 100) if total > 0 else 0

tempo_medio = (
    sum(tempos) / len(tempos)
    if tempos else 0
)

# Exibir métricas
col1, col2, col3, col4 = st.columns(4)

col1.metric("💬 Perguntas", total)

col2.metric("⏱️ Tempo médio", f"{tempo_medio:.2f}s")

col3.metric("🔢 Tokens utilizados", tokens)

col4.metric("❌ Taxa de erros", f"{taxa_erros:.1f}%")
