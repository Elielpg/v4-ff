# Estilo do canal · convites para a live da cobra

Referência fornecida pelo usuário: `ssstik.io_1795968687414.mp4`, 35,5 s, 576×576, 30 FPS. Análise visual em uma sequência de quadros de 1 s, abertura de 0,1 s e momentos em resolução original. Fala transcrita localmente com Whisper, com marcas de palavras. Não houve escuta direta; música, timbre e mixagem não são declarados idênticos aos da referência.

## O que a referência faz

1. Abre uma lacuna de curiosidade com “Você sabe como…?”. Mostra imediatamente o assunto em um telefone desenhado.
2. Acrescenta uma segunda pergunta para manter a curiosidade. Texto, linhas, ícones e contadores entram durante a fala.
3. Explica com poucos objetos por cena. O telefone desliza, surgem outras peças, a câmera gráfica acompanha a narrativa.
4. Apresenta um exemplo e usa “Tá duvidando?” para conduzir a uma ação.
5. Fecha com um convite visível, que continua na tela depois da fala.

O original é uma propaganda de ensino de animação e contém alegações de monetização e números de perfil. Para este canal, a demonstração é a interação com a cobra e a ação é visitar a live. Não se transferem as alegações comerciais ou os contadores da referência para o nosso perfil.

## Identidade visual adotada

- Fundo quase preto com pontos muito discretos e iluminação central suave.
- Traços brancos arredondados, brilho moderado, pictogramas e bolhas de conversa.
- Montserrat em peso alto nos títulos; textos curtos e legíveis no telefone.
- Uma ideia por cena. Entradas de 0,25–0,55 s, movimentos contínuos e cortes guiados pela narração.
- Formato vertical 1080×1920, 30 FPS. O vídeo quadrado de referência foi reinterpretado para a faixa segura do TikTok.
- A demonstração do jogo mantém as cores originais: é o contraste visual que entrega o que a abertura prometeu.
- Voz clara, trilha em segundo plano e efeitos discretos nas transições e no comentário.

## Estrutura reutilizável

| Trecho | Função | Exemplo |
| --- | --- | --- |
| Abertura | Pergunta que o vídeo responde | “Você sabe como essa cobra conversa com quem entra na live?” |
| Mecânica | Mostrar uma interação simples | “Você comenta. Ela responde.” |
| Demonstração | Entregar uma reação engraçada | Uma resposta sarcástica, com a cobra falando no jogo. |
| Convite | Propor uma ação específica | “Tá duvidando? Abre o perfil e vem testar na próxima live.” |

O piloto tem cerca de 21 s e reaproveita uma fala de humor produzida no projeto anterior: “Eu engoli um coach. Agora minha barriga quer vender curso.” Está identificado na tela como exemplo de interação. Não é uma gravação de um comentário real de espectador.

## Próximos ganchos para testar

1. “Você teria coragem de pedir um conselho pra essa cobra?” → pergunta de conselho → resposta curta → convite para fazer outra pergunta na live.
2. “Uma cobra pode ganhar uma discussão?” → pergunta boba ou provocação leve → reação engraçada → “vem tentar”.
3. “O que acontece quando você faz uma pergunta séria pra uma cobra sarcástica?” → uma explicação útil com humor → convite para testar outro assunto.

Quando o gancho diz que uma pergunta foi feita, mostre a pergunta e a resposta correspondente. Respostas roteirizadas devem continuar identificadas como demonstração. Reações espontâneas devem vir de uma gravação real; não apresentar uma fala escrita como depoimento de espectador.

## Como decidir o próximo vídeo

Altere somente a abertura ou a pergunta principal em cada teste. Registre tempo médio assistido, conclusão, visitas ao perfil e entradas na live próximas da publicação, quando disponíveis no painel. Compare com os resultados do próprio perfil; não há garantia de viralização ou de conversão. Para o convite funcionar, a próxima live deve permitir a interação mostrada.

## Arquivos editáveis

`index.html` organiza as cenas e o áudio; `compositions/` guarda os cinco trechos visuais e as legendas da demonstração. `assets/` contém fonte, filmagem, fala, música e efeitos. Os campos `hook`, `cta` e `handle` são variáveis do HyperFrames. Trocar texto não regenera a voz automaticamente: ajuste também o arquivo de voz e a duração da cena.

Use HyperFrames 0.9.106, Node.js 22 ou superior, Chrome/Chromium e FFmpeg. A primeira instalação da ferramenta usa internet; os arquivos de mídia e fonte deste projeto são locais. Com o projeto aberto:

```sh
npx --yes hyperframes@0.9.106 preview
npx --yes hyperframes@0.9.106 check --safe-zone tiktok
npx --yes hyperframes@0.9.106 render --workers 2 --fps 30 --quality high -o convite.mp4
```

O projeto pode ser continuado no HyperFrames desktop app. Os arquivos do jogo e do Termux não foram alterados. Nenhuma transmissão ou publicação no TikTok foi iniciada.
