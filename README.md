# Amanhecer na Arena

Um jogo de sobrevivência em primeira pessoa que roda no navegador. 48 tributos entram num prado florido e só um sai vivo. Você é Raimundo Abacate, do Distrito Acre (12).

![Trecho do jogo: a largada, a corrida, uma luta e a noite na arena](docs/promo.gif)

## Como jogar

Precisa de um navegador com WebGL2 e de internet, porque o Three.js e as fontes vêm de CDN.

```bash
git clone https://github.com/Lorenalgm/clareira-amanhecer.git
cd clareira-amanhecer
python3 -m http.server
```

Depois abra <http://localhost:8000>. Uma partida leva uns 10 minutos.

## A partida

1. Você começa numa plataforma, cercado pelos outros 47. Depois de dez segundos soa o gongo.
2. As armas ficam em volta do Relicário, no centro. Dá para correr até lá ou fugir.
3. O pólen das flores vermelhas, a névoa rosa da noite e a tempestade que vem da borda também machucam.
4. Água e comida acabam: beba no riacho ou no lago e procure pão e frutas. As missões no alto da tela apontam o caminho e rendem armas, presentes e aliados.
5. Suprimentos caem do céu de tempos em tempos, e os rivais também correm atrás.
6. Lia, do seu distrito, aceita uma aliança se você chegar perto sem atacar.
7. Quando você cai ou vence, sai um cartão com o resultado para compartilhar.

## Controles

| Tecla | Ação |
| --- | --- |
| `W` `A` `S` `D` | andar |
| `Shift` / `Espaço` | correr / pular |
| `C` / `Q` | agachar / esquivar |
| Clique | golpear |
| Botão direito | segurar e soltar para arremessar |
| `1` a `5`, roda do mouse | trocar de arma |
| `E` / `F` | pegar, beber ou ajudar / usar bandagem |
| `H` / `M` / `Esc` | atalhos / som / pausa |

No celular, o lado esquerdo da tela anda, o direito olha e os botões fazem o resto.

## Modo teste

Use o botão **Modo teste** na tela inicial, ou abra com `?teste` no endereço. Você começa invulnerável.

| Tecla | Ação |
| --- | --- |
| `T` | pular para a próxima fase |
| `V` | acelerar o tempo (1×, 4×, 10×) |
| `G` | ligar ou desligar a invulnerabilidade |
| `B` | chamar um rival para lutar |
| `J` | vida cheia e todas as armas |
| `K` | eliminar o rival mais próximo |

## Como o código está organizado

Tudo fica em `index.html`, sem etapa de build. O script é dividido por comentários `// ------`; procure pelo nome da seção.

| Quero mexer em | Seção |
| --- | --- |
| Terreno, água, plantas, céu | `terreno`, `água`, `flores silvestres`, `céu` |
| Ciclo de dia e noite | `sol, lua e hora` |
| Armas, dano e nomes dos distritos | `jogo: regras e dados` (`WEAPONS`, `VILLAGES`, `NAMES`) |
| Comportamento dos rivais | `inteligência dos tributos` |
| Ritmo, fases e tempestade | `diretor da partida` (e as tabelas `PHASES` e `TARGET`) |
| Sede, fome, missões e suprimentos | `sede, fome e missões` (`MISSOES`) |
| Partida com mais gente | `várias pessoas` |
| Placar e cartão de resultado | `dano, morte e fim` |

## Como contribuir

Issues e pull requests são bem-vindos.

- Faça um branch a partir de `main` e mantenha cada pull request em um assunto só.
- Escreva textos do jogo e comentários em português.
- O projeto usa só conteúdo original: não traga personagens, nomes, artes ou músicas de outras obras.
- Antes de abrir o pull request, jogue pelo modo teste até o fim e veja se o console está sem erros.
- Se mudar algo visual, anexe uma captura de tela.

Algumas ideias para começar: níveis de dificuldade, mais tipos de evento na arena e controle por gamepad.
