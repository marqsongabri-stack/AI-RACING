# AI Racing — Humano × Máquina

Jogo de corrida no navegador em que um visitante corre contra um **agente inteligente que aprende sozinho a pilotar**, com um **engenheiro de corrida baseado em LLM** que analisa a corrida e recebe comandos em linguagem natural.

🔗 **Acesse:** https://marqsongabri-stack.github.io/AI-RACING/

Projeto da disciplina de **Agentes Inteligentes**: Prof. Me. Sandro Silva Moreira (UniRV).
Equipe: _Marqson Gabriel, Glener Freitas_

---

## Como jogar

1. Digite seu nome, escolha a pista e a dificuldade e clique em **Iniciar corrida**.
2. Use as **setas** ou **WASD** (no celular, os botões abaixo da pista).
3. Complete **3 voltas no sentido horário**. Seu carro é o azul; o da IA é o laranja.
4. Ao terminar, clique em **Analisar minha corrida** para receber dicas do LLM.

## Como o agente aprende

O agente segue o ciclo **percepção → decisão → ação**, com **memória** e uma **função de utilidade**.

- **Percepção:** posição na pista, setor atual e três sensores de distância (esquerda, frente, direita).
- **Memória:** a pista é dividida em 48 setores. Cada setor guarda a **posição lateral** (dentro/fora) e um **fator de velocidade**.
- **Decisão e ação:** o carro segue a trajetória aprendida e calcula a velocidade pela curvatura à frente.
- **Aprendizado (tentativa e erro):** a cada volta de treino, o agente muda um pouco 4 trechos da pista. A **utilidade** é o tempo do trecho: se ficou mais rápido sem sair da pista, a mudança é mantida e a próxima tentativa vai na mesma direção, com um passo maior. Se piorou, a mudança é desfeita e a direção se inverte.
- **Atribuição de crédito:** ao sair da pista, o agente reduz a velocidade no setor do erro e nos 3 anteriores, onde deveria ter freado.
- **Exploração × explotação:** no treino o agente experimenta. Na corrida ele só usa o que aprendeu.

Botões úteis: **Treinar IA** (com opção **Turbo**) e **Zerar memória da IA**. O gráfico mostra o tempo de volta caindo, e a linha colorida na pista mostra a trajetória aprendida (vermelho = cautelosa, verde = rápida).

Em simulação de 300 voltas no nível Difícil, o agente ficou de **14% a 33% mais rápido**, conforme a pista.

## Engenheiro de corrida (LLM)

- **Analisar minha corrida:** compara o humano com a IA setor a setor e dá dicas.
- **Explicar o que a IA aprendeu:** interpreta os números e a trajetória aprendida.
- **Comando em linguagem natural:** por exemplo, _"deixe a IA mais agressiva e treine 30 voltas"_. O LLM responde em JSON escolhendo **ferramentas** (`treinar`, `ajustar`, `configurar`, `zerar_memoria`, `consultar`, `responder`), e a tela mostra cada passo: pensamento → ação → observação.
- **Ver o prompt enviado:** mostra o prompt completo, montado com técnicas de engenharia de prompts.

Provedores: **Google Gemini / Vertex AI**, OpenAI, Anthropic Claude, **Ollama** (modelos locais como LLaMA) e um modo **Offline** por regras, que funciona sem internet e não usa LLM.

## Conceitos da disciplina aplicados

| Conceito (aula) | Onde aparece no projeto |
|---|---|
| Agente reativo com estado (memória) | Sensores + memória por setor salva no navegador |
| Agente baseado em utilidade | Tempo do trecho como medida de "quão bom" é cada ajuste |
| Agente de IA = LLM + memória + ferramentas | Planejador LLM que escolhe e executa ferramentas em vários passos |
| Engenharia de prompts | Persona, contexto, delimitadores ´´´, tarefa dividida em passos, formato JSON, restrições, exemplo few-shot |
| Amostragem / temperatura | Controle de temperatura na interface |
| RAG | Base de conhecimento sobre pilotagem e sobre o agente, recuperada por palavras-chave e inserida no prompt (versão simplificada, sem embeddings) |

## Configurar a chave da API

A chave **não fica no código** do repositório.

- Cole a chave no campo **Chave da API** e marque _Lembrar a chave só neste computador_; **ou**
- Abra uma vez `https://SEU-USUARIO.github.io/NOME-DO-REPO/#chave=SUA_CHAVE`. O site salva a chave no navegador e a remove da barra de endereço.

Depois, clique em **Testar conexão com o LLM**.

> ⚠️ Nunca faça commit de chaves de API. Configure um limite de gasto e revogue a chave após o evento.

Para usar o **Ollama** localmente: `OLLAMA_ORIGINS=* ollama serve` e `ollama pull llama3.2`.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo (`index.html`), sem bibliotecas nem servidor. A memória da IA e o ranking ficam no `localStorage` do navegador.

## Limitações

- Física simplificada (sem modelo de pneu ou aderência). Nas pistas fáceis, a trajetória aprendida não é idêntica à de uma corrida real.
- O agente conhece o formato da pista (modelo interno do ambiente). Os sensores são usados para frenagem de emergência e para desviar do rival.
- O aprendizado é local a cada navegador e a cada combinação de pista e dificuldade.
