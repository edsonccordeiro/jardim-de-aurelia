# Jardim de Aurélia

![Vista em primeira pessoa do Jardim de Aurélia, com o coreto ao centro, um caminho florido e a fonte à direita.](assets/jardim-de-aurelia.jpg)

Jogo de exploração em primeira pessoa em um jardim ensolarado, com trilhas entre canteiros, um lago e um coreto. Reúna as três luzes douradas, volte à mesa do coreto e pressione **E** para tomar café.

O jogo inteiro está no [index.html](index.html). O navegador gera a geometria, as texturas e o áudio localmente com JavaScript, WebGL 2 e Web Audio.

## Criação com IA

O Codex usou o [prompt original](PROMPT.md) para ampliar uma versão anterior do jogo e testar o resultado no navegador.

| Dados da execução | Valor |
| --- | --- |
| Modelo registrado pelo Codex | `gpt-6.3-astra` |
| Esforço de raciocínio | `ultra` |
| Tempo de execução do prompt | **17 min 36 s** |

O tempo inclui a implementação e os testes. A publicação no GitHub e as atualizações do README ocorreram depois.

## Como jogar

1. Baixe o [arquivo do jogo](https://raw.githubusercontent.com/edsonccordeiro/jardim-de-aurelia/main/index.html) e salve-o como `index.html`.
2. Abra o arquivo em um navegador com WebGL 2 e aceleração gráfica habilitada.
3. Selecione **Entrar no jardim**.

Depois de baixar, você pode jogar offline. Não é preciso instalar dependências nem iniciar um servidor.

| Controle | Ação |
| --- | --- |
| W, A, S, D | Caminhar |
| Mouse ou setas | Olhar ao redor |
| Shift | Correr |
| Espaço | Pular |
| E | Sentar ou levantar |
| Esc | Pausar |
| F3 | Mostrar ou ocultar as métricas de desempenho |

Se o navegador bloquear a captura do mouse, clique e arraste para olhar ao redor.

## Desempenho

O modo automático ajusta a resolução interna e os efeitos para buscar intervalos abaixo de 30 ms entre quadros. O resultado depende do navegador e do equipamento.

Em **Configurações → Testar desempenho**, um percurso de 15 segundos mede a média, o percentil 99, o pico e a quantidade de quadros acima de 30 ms.
