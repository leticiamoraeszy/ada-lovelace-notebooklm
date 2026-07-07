<div align="center">

# 🔮 Ada Lovelace: a primeira programadora da história
### Caderno temático construído com NotebookLM


</div>

---

## 📑 Sumário

- [Contexto e Objetivos](#-contexto-e-objetivos)
- [Curadoria de Fontes](#-curadoria-de-fontes)
- [Engenharia de Prompts e Cicatrizes](#-engenharia-de-prompts-e-cicatrizes)
- [Miniguia de Estudo](#-miniguia-de-estudo-entrega-final)
- [Notebook](#-notebook)

---

## 🎯 Contexto e Objetivos

**Tema escolhido:** Ada Lovelace e o nascimento da programação.

**Motivação:** Como aspirante a desenvolvedora backend, quero entender as raízes históricas e conceituais da programação, conectando os princípios que Ada Lovelace descreveu no século XIX (sequência de instruções, variáveis, iteração) aos conceitos que aplico hoje estudando Python.

**Objetivos de estudo:**

- 🔎 Entender a real contribuição de Ada Lovelace para a computação, separando fato histórico de mito
- 🧮 Identificar os conceitos de programação presentes na Nota G (considerada o primeiro algoritmo publicado)
- 🧠 Praticar engenharia de prompts em uma ferramenta de IA baseada em fontes (NotebookLM)
- 📘 Produzir um material de estudo estruturado e reutilizável sobre o tema

---

## 📚 Curadoria de Fontes

| # | Fonte | Tipo / Origem | Por que foi escolhida |
|---|-------|---------------|------------------------|
| 1 | "A VERDADE SOBRE ADA LOVELACE" | Canal Universo Discreto | Discute a autenticidade do título de Ada como a primeira programadora, explorando a complexidade da Nota G e a utilidade da sequência dos números de Bernoulli para demonstrar o potencial da Máquina Analítica. |
| 2 | "ADA LOVELACE, A mulher que criou o PRIMEIRO ALGORITIMO DA HISTÓRIA" | Canal Memórias Notáveis | Fornece uma biografia completa, detalhando sua infância sob a vigilância da mãe, sua educação rigorosa em matemática e o legado celebrado no Dia de Ada Lovelace. |
| 3 | "Ada Lovelace - A primeira programadora da História - Vida, morte e legado." | Canal Um canal de História | Resume sua trajetória desde o desejo de criar uma máquina de voar na infância até sua morte prematura aos 36 anos, destacando a homenagem póstuma do Departamento de Defesa dos EUA. |
| 4 | "Ada Lovelace and the Analytical Engine" | Universidade de Oxford / Bodleian | Foca no desenvolvimento de suas habilidades matemáticas e como sua tradução do artigo de Luigi Menabrea triplicou de tamanho com suas notas adicionais. |
| 5 | "Ada Lovelace and the first computer programme in the world" | Max-Planck-Gesellschaft | Analisa o pioneirismo de Ada sob uma perspectiva moderna, discutindo sua visão de que máquinas poderiam processar música, letras e imagens. |
| 6 | "Ada Lovelace e o mistério do bug original" | Gotodata | Explora a possibilidade de erros tipográficos na Nota G, argumentando que enfrentar bugs é, por si só, uma prova de que ela era efetivamente uma programadora. |
| 7 | "Ada Lovelace \| Babbage Engine" | Computer History Museum | Explica a transição fundamental que Ada articulou: a mudança do cálculo (quantidades) para a computação (manipulação de símbolos). |
| 8 | "Ada Lovelace: The First Computer Programmer" | Canal Biographics | Aborda a influência de seu pai, Lord Byron, em sua vida e como suas notas influenciaram pioneiros do século XX, como Alan Turing. |
| 9 | "Ada Lovelace: quem foi, importância, resumo" | Brasil Escola | Oferece uma síntese educacional de seu algoritmo teórico e explica como a "nota G" continha as instruções para a Máquina Analítica realizar decisões lógicas e repetições. |
| 10 | "Ada Lovelace: the power of imagination and poetical science" | Ness Labs | Destaca suas estratégias de pensamento, especialmente a habilidade de conectar áreas distintas do conhecimento através do que ela chamava de "ciência poética". |
| 11 | "Ada Lovelace: the visionary who imagined computers composing music..." | BBC Music Magazine | Detalha sua formação musical como pianista e harpista, o que fundamentou sua visão de que computadores poderiam compor peças musicais complexas. |
| 12 | "Did Ada Lovelace's Note G Have a Bug?" | Clueless Pundit | Realiza uma investigação técnica detalhada, identificando que o algoritmo publicado exigia reparos na Operação 4 (divisão invertida) e na Linha 24 (erro de sinal) para funcionar corretamente. |
| 13 | "LADY LOVELACE: A CONDESSA DOS ALGORITMOS" | UFAL (Artigo Acadêmico) | Artigo acadêmico que discute os desafios enfrentados por Ada em uma sociedade patriarcal e sua conexão com a tecnologia dos cartões perfurados do tear de Jacquard. |
| 14 | "So Who Created the First Computer Bug?" | Medium | Debate a controvérsia sobre a autoria do algoritmo e menciona que o próprio Babbage admitiu que Ada detectou um erro grave em seus rascunhos originais. |
| 15 | "The Brilliant Mind of Ada Lovelace" | Canal SciShow | Enfatiza como Ada estava décadas à frente de seu tempo, ganhando a admiração de cientistas renomados como Michael Faraday. |

> 💡 **Nota de upload:** páginas em HTML e transcrições de vídeos foram consolidadas e organizadas de forma estável no NotebookLM para garantir citações precisas entre fontes acadêmicas, jornalísticas e de divulgação científica.

---

## 🔧 Engenharia de Prompts e Cicatrizes

Cada bloco documenta uma pergunta estratégica, as variações de prompt testadas e as dificuldades encontradas no caminho. Clique para expandir cada uma.

<details>
<summary><strong>1. Ada foi mesmo a primeira programadora da história?</strong></summary>

<br>

- **Prompt:** "Ada lovelace foi a primeira programadora mulher da historia?"
- **Resposta:** Sim, **Ada Lovelace é amplamente reconhecida como a primeira programadora da história**, sendo a responsável por escrever o primeiro algoritmo a ser processado por uma máquina. De acordo com as fontes, sua contribuição fundamental ocorreu entre 1842 e 1843, quando ela traduziu um artigo do engenheiro italiano Luigi Menabrea sobre a **Máquina Analítica de Charles Babbage**. Durante esse processo, Ada adicionou suas próprias observações detalhadas, organizadas em notas de "A" a "G", que acabaram tendo o triplo do tamanho do artigo original. Os principais pontos que sustentam seu pioneirismo incluem:
  * **O Primeiro Algoritmo:** Na **"Nota G"**, ela descreveu um diagrama e uma sequência lógica de instruções para que a máquina calculasse os **números de Bernoulli**. Este é considerado o primeiro programa de computador já documentado.
  * **Visão Além dos Números:** Diferente de seus contemporâneos, incluindo o próprio Babbage, Ada percebeu que a máquina poderia manipular símbolos além de quantidades numéricas. Ela previu que computadores poderiam ser usados para processar letras, imagens e até **compor músicas complexas**.
  * **Conceitos Modernos:** Em seus estudos, ela ajudou a formular conceitos que ainda são fundamentais na programação atual, como as **sub-rotinas** e o **loop recursivo** (repetição de comandos).
  
  Embora existam debates entre biógrafos sobre a extensão da originalidade de Ada em relação ao trabalho de Babbage, os documentos indicam que o próprio inventor reconheceu a genialidade dela, mencionando inclusive que **ela corrigiu erros graves** que ele havia cometido nos cálculos dos números de Bernoulli. O legado de Ada Lovelace foi redescoberto no século XX, influenciando pioneiros como Alan Turing. Em sua homenagem, o Departamento de Defesa dos Estados Unidos nomeou a linguagem de programação **ADA** em 1980.
- **Dificuldade:** Nenhuma grande — resposta já veio equilibrada.
- **Link da conversa:** `[https://google.com](https://notebooklm.google.com/notebook/a0c9b36d-a92a-442b-911f-0a338794b27c)`

</details>

<details>
<summary><strong>2. O que é a Nota G e por que ela importa?</strong></summary>

<br>

- **Prompt:** "Com base nas fontes disponiveis, explique por que nota G foi o primeiro algoritmo e como os conceitos de Ada Lovelace foram fundamentais paraa programação atual, citando fontes."
- **Resposta:** A **Nota G** é considerada o primeiro algoritmo da história porque contém a descrição detalhada e metódica de uma sequência de operações para que uma máquina calculasse os **números de Bernoulli**. Esse trabalho foi publicado em 1843, quando Ada Lovelace traduziu um artigo do engenheiro Luigi Menabrea sobre a **Máquina Analítica** de Charles Babbage, adicionando notas próprias que triplicaram a extensão do texto original.
  
  ### Por que a Nota G foi o primeiro algoritmo?
  * **Sequência Lógica para Máquina:** Na Nota G, Ada elaborou um diagrama que funcionava como uma série de instruções passo a passo, projetadas especificamente para serem implementadas e processadas por um computador.
  * **Complexidade Matemática:** Ela utilizou os números de Bernoulli (uma sequência complexa de números racionais) para demonstrar as aplicações práticas da máquina de Babbage.
  * **Correção de Erros:** A profundidade de seu entendimento era tamanha que ela chegou a **detectar e corrigir erros graves** nos cálculos que o próprio Babbage havia realizado para essa sequência.
 

<br>
<details>
<summary><strong>3. Qual foi o erro algébrico que Ada Lovelace encontrou nos cálculos de Babbage?</strong></summary>

<br>

- **Prompt:** "Qual erro algébrico foi esse?"
- **Resultado:** A resposta inicial foi incompleta. O NotebookLM apenas informou que Ada havia encontrado um **"erro grave"** nos cálculos de Charles Babbage para os números de Bernoulli, mas não explicou qual era esse erro nem forneceu detalhes técnicos.

- **Dificuldade:** Como as fontes carregadas inicialmente mencionavam apenas que Ada corrigiu um erro de Babbage, mas não descreviam sua natureza, a resposta permaneceu vaga.

- **Estratégia utilizada:** Adicionei novas fontes ao NotebookLM, incluindo artigos técnicos e materiais que analisavam a **Nota G** em profundidade, especialmente estudos modernos sobre a execução do algoritmo publicado por Ada.

- **Prompt (após adicionar novas fontes):** "Qual erro algébrico foi esse?"

- **Resposta:** Com as novas fontes, o NotebookLM conseguiu fornecer uma explicação muito mais detalhada. A IA esclareceu que as fontes históricas **não registram exatamente qual foi o erro algébrico cometido por Babbage**, apenas que Ada detectou um "grave mistake" durante os cálculos dos números de Bernoulli.

  Além disso, apresentou erros identificados por pesquisadores modernos na versão publicada da **Nota G**, entre eles:

  - **Operação 4:** a divisão aparece como **V₅ / V₄**, quando o correto seria **V₄ / V₅**.
  - **Linha 24:** há um erro de sinal na operação final (**V₁₃ + V₂₄ → V₂₄**), sendo que o correto seria **V₂₄ − V₁₃ → V₂₄**.
  - **Linha 21:** alguns pesquisadores também apontam uma possível falha tipográfica nessa linha.

  A resposta também explicou que, caso o algoritmo fosse executado exatamente como publicado, o resultado obtido seria **−139/630**, enquanto o valor correto do oitavo número de Bernoulli é **−1/30**.

- **Aprendizado:** Esse prompt mostrou como a qualidade das respostas do NotebookLM depende diretamente das fontes disponíveis. Inicialmente, a IA apenas repetiu a informação presente nas fontes originais. Após ampliar a base documental com artigos técnicos especializados, ela passou a relacionar pesquisas modernas sobre a Nota G e forneceu uma resposta muito mais completa e contextualizada.

- **Link da conversa:** `[https://google.com](https://notebooklm.google.com/notebook/a0c9b36d-a92a-442b-911f-0a338794b27c)`

</details>
  
