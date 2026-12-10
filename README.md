🖥️ Campo Minado — Edição Fonte de Alimentação

Um jogo de Campo Minado inspirado no clássico **Minesweeper**, com uma temática de hardware de computador. O tabuleiro representa uma placa-mãe instalada em um gabinete, e as minas são fontes de alimentação que precisam ser identificadas e marcadas com o selo **80 Plus**.

## 🎮 Como jogar

O objetivo é revelar todas as casas que não contêm fontes de alimentação, sem clicar em uma fonte.

- **Clique com o botão esquerdo:** revela uma casa.
- **Clique com o botão direito:** marca ou desmarca uma possível fonte com o selo 80 Plus.
- **Celular:** pressione e segure uma casa para marcá-la.
- **Modo selo:** permite marcar casas com um toque ou clique.
- **Clique em um número:** se houver a quantidade correta de selos ao redor, revela as casas vizinhas não marcadas.
- **Primeiro clique:** é sempre seguro.

Os números exibidos nas casas reveladas indicam quantas fontes existem nas oito posições vizinhas. Use essas pistas para descobrir onde estão as fontes.

## 🧩 Níveis de dificuldade

| Nível | Tamanho do tabuleiro | Quantidade de fontes |
|---|---:|---:|
| Fácil | 9 × 9 | 10 |
| Médio | 16 × 16 | 40 |
| Difícil | 30 × 16 | 99 |

## ⏱️ Recursos

- Cronômetro que começa no primeiro movimento.
- Contador de fontes ainda não marcadas.
- Três níveis de dificuldade.
- Reinício rápido pelo botão de energia.
- Modo selo para facilitar o uso em telas sensíveis ao toque.
- Efeito visual, sonoro e vibração ao encontrar uma fonte (quando o dispositivo oferece suporte).
- Registro do melhor tempo de cada nível, salvo localmente no navegador.
- Interface adaptável a diferentes tamanhos de tela.
- Respeito à preferência do sistema por movimento reduzido.

## ⌨️ Atalhos do teclado

| Tecla | Ação |
|---|---|
| `R` | Reinicia a partida |
| `F` | Liga ou desliga o modo selo |

## 🚀 Como executar

O jogo é feito em HTML, CSS e JavaScript e não exige instalação de dependências ou servidor.

1. Baixe ou copie o arquivo `Campo Minado.html`.
2. Abra o arquivo em um navegador moderno, como Google Chrome, Microsoft Edge ou Firefox.
3. Escolha um nível e comece a jogar.

## 💾 Recordes

O melhor tempo é armazenado no `localStorage` do navegador, separadamente para cada nível. Os recordes ficam salvos no navegador e no dispositivo em que a partida foi realizada; limpar os dados do navegador pode apagá-los.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura do jogo.
- **CSS3:** layout, aparência do gabinete, tabuleiro e animações.
- **JavaScript:** lógica do Campo Minado, cronômetro, controles, efeitos e armazenamento dos recordes.
- **Web Audio API:** geração do efeito sonoro de explosão.
- **Web Animations API:** animações da explosão.
- **LocalStorage:** armazenamento dos melhores tempos.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis. Em celulares, é possível marcar casas mantendo o toque pressionado ou ativando o modo selo.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

**Cuide para não explodir o gabinete!** 💥💣
