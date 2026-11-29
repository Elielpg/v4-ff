# Conversa local e fontes públicas — Termux 0.4.2

Complemento para o Snake Reyers 0.1.9, de Thiago Reyeres. Mantém o jogo, a identidade da Serpente do Abismo, o modelo Qwen já instalado, a voz, os provedores existentes, as chaves, as músicas, a renderização, o progresso e as filas. Não é um novo treinamento nem a instalação de um modelo maior.

## O que muda

O modo de conversa gera também as saudações pelo Qwen, em vez de interceptar “oi” com uma frase pronta. O contexto conserva as duas últimas trocas por pessoa durante uma hora, para até 128 pessoas. A orientação pede primeira pessoa, português brasileiro, resposta ao assunto antes da piada, sarcasmo gentil e acolhimento sem ironia em assuntos sérios. A personalidade e os bloqueios originais de conteúdo e exposição do prompt continuam ativos.

A consulta externa acrescenta pequenos trechos de fontes públicas ao contexto da pergunta. Não dá ao modelo acesso ao terminal, execução de comandos, navegação livre, arquivos pessoais ou instalação de ferramentas. Não muda a forma de execução das ações do jogo.

| Fonte | Uso e limite |
| --- | --- |
| Wikipédia PT, com alternativa EN | Até dois resultados; somente o primeiro trecho entra no contexto do Qwen. Não comprova por si só que um fato continua atual. |
| Google Notícias RSS | Até duas manchetes com data; não lê o texto completo da reportagem nem confirma alegações das manchetes. Pedidos de notícias de hoje usam filtro de um dia. |
| Frankfurter | Referência diária de dólar americano, euro ou libra em reais. Informa a data efetiva da cotação; não representa negociação ao vivo, preço de cartão ou criptomoeda. |
| wttr.in | Clima com localidade informada e confirmada, ou previsão de amanhã. Se o serviço retorna apenas um bairro sem permitir confirmar a cidade, a consulta é recusada. No teste público de Recife isso ocorreu; não se declara que o clima funciona para toda cidade. |

Os valores estruturados de câmbio e clima são formatados diretamente com os dados recebidos. O Qwen não recalcula nem escolhe a data desses valores. Perguntas gerais, notícias e conversa continuam passando pelo modelo. Dados atuais sem confirmação recebem aviso; não são substituídos por um palpite apresentado como fonte.

Conversas pessoais, saudações, contas simples e padrões conhecidos de dados privados não provocam busca. O tema público digitado é enviado ao provedor escolhido; os argumentos de nome do espectador, histórico, chaves e estado da LIVE não são enviados. A filtragem não é uma ferramenta geral de anonimização: não coloque informações pessoais em perguntas destinadas a consultas públicas.

## Instalar na cópia que já funciona

Pare o jogo com **Ctrl+C** e espere o prompt. O Tor pode continuar na outra sessão. Execute:

```sh
cd ~/SNAKE_REYERS_TERMUX_0_2 &&
curl -fL 'https://raw.githubusercontent.com/Elielpg/v4-ff/main/SNAKE_REYERS_CONVERSA_FONTES_V042.sh' -o "$HOME/snake-ia-v042.sh" &&
bash "$HOME/snake-ia-v042.sh" "$PWD" &&
bash start.sh
```

O reparador é autocontido: não instala dependências por APT, não baixa pesos e não consulta uma API paga. Cria backup antes de substituir os arquivos e ativa uma única vez **conversa por IA**, **personalidade/contexto** e **fontes externas**. O provedor selecionado permanece o mesmo; no painel escolha **Qwen local** se outro estiver selecionado. As escolhas feitas depois da primeira aplicação são preservadas.

Abra ou recarregue `http://127.0.0.1:9393` e confira **Termux 0.4.2**. Na seção da IA:

1. Mantenha a personalidade e a memória local ativadas.
2. Use **Conversar por IA inclusive nas saudações** para a nova conversa. Desmarcar recupera a saudação rápida anterior.
3. Comece com resposta **Equilibrada**, até 220 caracteres. **Curta** usa até 150; **Conversa** permite 320 e pode demorar mais.
4. Abra **Conhecimento externo · fontes e consulta** para ativar/desativar consultas, testar uma pergunta, ver os links da última busca e limpar o cache.

Desativar a consulta ou ficar sem internet não impede a conversa com o conhecimento do Qwen. Consultar fontes precisa de internet, mas não de chave. Se uma fonte de dados atuais estiver indisponível, a cobra avisa. A consulta de teste exibe as fontes; não gera voz nem testa sozinha o modelo.

O ZIP `SNAKE_REYERS_TERMUX_0_4_2.zip` contém o adaptador completo, na pasta estável `SNAKE_REYERS_TERMUX_0_2`. Continua precisando da cópia original do jogo e dos modelos locais do usuário; não inclui EXE/PCK, pesos, chaves, progresso ou conteúdo privado do criador. Na instalação em uso, prefira o reparador acima.

## Arquivos e arquitetura

| Arquivos | Responsabilidade |
| --- | --- |
| `snake_termux/knowledge.py` | Planejamento de consulta, fontes HTTPS fixas, validação, cache, limites e rotas do painel. |
| `snake_termux/local_social.py` | Conversa, memória existente, seleção do contexto, respostas com dados estruturados e corte em frase completa. |
| `snake_termux/client.py` | Mensagens para o Qwen local; fontes entram como dados, separadas das instruções; geração e parada do texto transmitido em partes. |
| `snake_termux/integration.py` | Instalação das rotas e adaptação do provedor, mantendo os caminhos existentes. |
| `snake_termux/cloud_ui.js`, `ui.js` | Controles de conversa e fontes, links e versão do complemento. |
| `snake_termux/knowledge_update.py`, `tools/build_repairs.py`, `tools/restore_adapter.py` | Migração única, reparador, backup e reversão das três preferências novas. |
| `tests/test_knowledge.py` | Testes de fontes, erros, privacidade, contexto, frases completas, atualização e reversão. |

Fluxo: comentário admitido pela fila → memória curta e análise da pergunta → consulta opcional → Qwen local ou formatação dos valores estruturados → limpeza do texto → voz já selecionada → reprodução no jogo e confirmação. As ações de presentes e as regras do jogo continuam no caminho existente.

Há apenas uma consulta externa em andamento, sem uma segunda fila de buscas. O limite é de 12 consultas por minuto, com espera em caso de resposta HTTP 429 e sem repetição infinita. O transporte tem orçamento de 2,8 segundos e limite de 200 KB por resposta. Resolução DNS e comportamento da rede do sistema ainda podem exceder o orçamento; não é uma garantia de tempo total em toda rede.

O cache privado guarda até 48 consultas por chave de hash: enciclopédia/câmbio por uma hora, notícias por três minutos, clima por dez minutos e falhas por 20 segundos. Não contém nome do usuário nem o histórico da conversa; os temas podem constar dos textos e URLs das fontes. O arquivo é salvo com permissão 0600. O painel oferece limpeza. Links de terceiros vindos das páginas não são seguidos, e redirecionamentos não são aceitos.

Permanecem as regras da 0.4.0: presentes recebidos com prioridade e registro até a confirmação da fala; no máximo três comentários aguardando; novas mensagens rejeitadas quando essa fila está cheia; boas-vindas agrupadas. Uma pergunta pesquisada pode ocupar o atendimento por mais tempo, mas não cria uma fila ilimitada nem remove o registro dos presentes.

## Evidências e limites

Os resultados detalhados estão em `docs/evidence/*V042*` e no relatório `SNAKE_REYERS_VALIDACAO_V042.json`. Incluem os testes Python do adaptador e do código original, os três testes Node originais, teste do painel a 390 px com consulta pública real e conversas com Qwen3-4B-Instruct-2507 Q4_K_M real em CPU Linux.

Nas seis perguntas principais ao Qwen real, a cobra respondeu à saudação, acompanhou o assunto astronomia, lembrou esse assunto na pergunta seguinte, explicou buracos negros, leu a cotação com a data correta e acolheu uma mensagem de desânimo. As respostas que passaram pelo modelo demoraram aproximadamente 5,8 a 19,4 segundos no computador de teste. A cotação usou cache e formatação direta. **Esses números não são benchmark do Realme GT3, não incluem a voz e não demonstram ganho de velocidade no aparelho.**

Os testes reais encontraram falhas que foram corrigidas: data da referência tratada como “hoje”, corte no meio da palavra após remover emoji e busca enciclopédica indevida para uma brincadeira pessoal. Os testes de regressão cobrem esses casos. Também mostraram que o modelo pequeno pode produzir comparações fracas e inventar detalhes: a orientação de personalidade e uma fonte não garantem precisão universal ou sarcasmo adequado em toda resposta. Não se promete conversar corretamente sobre literalmente qualquer coisa.

Não houve LIVE real, transmissão RTMP ou teste físico no Android nesta entrega. A estabilidade prolongada, o congelamento relatado, o uso durante captura e a latência final de pergunta até áudio no GT3 permanecem para validação no telefone. Esta atualização não muda drivers, animação da cobra ou renderização.

## Vídeo de convite

`COFRA_ENGOLI_UM_COACH_V1.mp4`: vídeo vertical de humor, com o jogo original animado, voz Piper em português, legendas, cortes, efeitos próprios e trilha Neon Garden CC0. Gancho: **“Eu engoli um coach. Agora minha barriga quer vender curso.”** Convite final para fazer perguntas na LIVE de `@linel.exe`.

Exportação de 12,2 segundos, 720 × 1280, 30 FPS, H.264/AAC. A cena foi produzida offline com o MovieMaker do Godot; a fonte efetiva do jogo é 540 × 960, ampliada na edição. Isso não demonstra execução em tempo real a 30 FPS no GT3. O vídeo não contém eventos falsos de doação ou uma transmissão em andamento. Voz sintetizada por IA; roteiro de humor fictício.

## Backup e reversão

O reparador informa a pasta em `state/launcher-backups/knowledge-v042.*`. Ela contém os arquivos anteriores e `REVERTER.py`. Pare o jogo, substitua o caminho abaixo pelo backup informado e execute:

```sh
python3 /caminho/do/backup/REVERTER.py
bash start.sh
```

A reversão restaura os arquivos e o estado anterior das três preferências migradas. Não apaga modelos, músicas, progresso, chaves ou outras configurações privadas. O cache de fontes e a memória podem ser apagados separadamente pelos controles do painel. Um segundo uso do reparador não deve ser usado para forçar as preferências novamente: altere-as pelo painel.
