## NeoControlLab

**Dado eletrônico em matriz de LEDs NeoPixel com Raspberry Pi Pico W**

`C` · `Raspberry Pi Pico SDK` · `CMake` · `GPIO e interrupções` · `PIO (WS2812)` · `Pinagem compatível com a BitDogLab`

[Compilação](#compilação-e-gravação) · [Funcionamento](#funcionamento) · [Hardware](#hardware-e-pinagem) · [Estrutura](#estrutura-de-pastas)

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura do NeoControlLab" width="820">

Firmware em C que transforma a placa em um dado eletrônico: ao pressionar o botão A, a matriz de LEDs exibe uma sequência de números aleatórios, simulando o dado rolando, e para em um resultado de 1 a 6. O botão é tratado por interrupção, sem travar o programa.

**Residência tecnológica EmbarcaTech · Isabel Conceição Sousa**

### Sumário

- [Descrição do problema](#descrição-do-problema)
- [Objetivo](#objetivo)
- [Tecnologias](#tecnologias)
- [Hardware e pinagem](#hardware-e-pinagem)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Compilação e gravação](#compilação-e-gravação)
- [Funcionamento](#funcionamento)
- [Saída serial](#saída-serial)
- [Decisões de projeto](#decisões-de-projeto)
- [Limitações e próximos passos](#limitações-e-próximos-passos)

### Descrição do problema

Ler um botão verificando seu estado o tempo todo (polling) desperdiça processamento e pode perder cliques rápidos. Em sistemas embarcados, eventos externos devem ser tratados por interrupção, mantendo o laço principal livre para outras tarefas.

### Objetivo

- configurar um botão com resistor de pull-up interno e interrupção na borda de descida;
- gerar números aleatórios com semente baseada no tempo;
- desenhar números de 1 a 6 em uma matriz de LEDs endereçáveis;
- organizar o código em módulos separados por responsabilidade.

### Tecnologias

| Tecnologia | Uso |
|---|---|
| C | Linguagem do firmware |
| Raspberry Pi Pico SDK | Acesso a GPIO, interrupções, temporização e PIO |
| CMake | Sistema de compilação |
| PIO (Programmable I/O) | Geração do sinal dos LEDs WS2812 sem ocupar o processador |
| USB serial | Mensagens de acompanhamento (`printf`) |

### Hardware e pinagem

| Componente | Conexão | Observação |
|---|---|---|
| Botão A | GPIO 5 | Entrada com pull-up interno; interrupção na borda de descida |
| Matriz NeoPixel (WS2812) | `LED_PIN`, definido no driver | Na BitDogLab, a matriz 5x5 fica no GPIO 7 |

### Estrutura de pastas

```
tarefa7/
├── NeoControlLab.c          # Laço principal, interrupção do botão e sorteio
├── numeros_neopixel.c/.h    # Desenho dos números de 1 a 6 na matriz
├── efeito_curva_ar.c/.h     # Efeito visual de cores
├── testes_cores.c/.h        # Rotinas de teste da matriz
├── docs/arquitetura.png
├── CMakeLists.txt
└── pico_sdk_import.cmake
```

### Compilação e gravação

Windows, Linux ou macOS com:

- Raspberry Pi Pico SDK 1.5 ou superior (a forma mais simples é a extensão **Raspberry Pi Pico** do VS Code, que instala SDK, toolchain ARM e CMake);
- placa Raspberry Pi Pico W ou BitDogLab;
- cabo USB com dados.

O `CMakeLists.txt` usa o driver `LabNeoPixel/` (fornecido no material da residência), que deve estar na raiz do projeto.

```bash
mkdir build && cd build
cmake ..
make
```

Para gravar: segure o botão **BOOTSEL** da placa, conecte o cabo USB, solte o botão e copie o arquivo `.uf2` gerado em `build/` para a unidade **RPI-RP2** que aparecer. A placa reinicia com o novo firmware.

### Funcionamento

1. Na inicialização, todos os LEDs acendem em vermelho por 0,5 s para indicar que o sistema está pronto.
2. A semente do gerador aleatório é definida com `time_us_32()`, para que cada execução tenha uma sequência diferente.
3. Ao pressionar o botão A, a rotina de interrupção apenas sinaliza o evento em uma variável `volatile`.
4. O laço principal detecta o sinal e sorteia quantas trocas vai fazer (entre 10 e 30).
5. A cada 300 ms, um número de 1 a 6 é sorteado e desenhado na matriz, simulando o dado rolando.
6. O último número sorteado permanece na matriz até o próximo clique.

### Saída serial

```
Sistema pronto. Aguardando botão A (GPIO 5)...
Botão A pressionado! Sorteando...
Número sorteado: 4
Número sorteado: 2
...
Aguardando nova pressão do botão...
```

### Decisões de projeto

| Decisão | Motivo |
|---|---|
| Interrupção em vez de polling | Resposta imediata ao clique, com o laço principal livre |
| Rotina de interrupção mínima | Só altera uma flag; o trabalho pesado fica no laço principal, como recomendado |
| Variável `volatile` | Garante que o compilador sempre leia o valor atualizado pela interrupção |
| Semente com o tempo em microssegundos | Evita que o dado repita a mesma sequência a cada reinício |
| Módulos separados | Desenho, efeitos e testes podem ser reutilizados em outros projetos |

### Limitações e próximos passos

- Não há tratamento de debounce; cliques muito rápidos podem gerar dois eventos.
- Próximos passos: debounce por tempo, som no buzzer ao parar o dado e exibição do resultado no display OLED da BitDogLab.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
