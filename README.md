## NeoControlLab | Matriz NeoPixel com Raspberry Pi Pico W

Firmware em C para Raspberry Pi Pico W que funciona como um dado eletrônico: ao pressionar o botão A, o sistema sorteia um número de 1 a 6 e o exibe em uma matriz de LEDs NeoPixel, com efeitos visuais de transição.

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura do NeoControlLab" width="820">

### Funcionamento

1. O botão A (GPIO 5) é tratado por interrupção na borda de descida, sem travar o laço principal.
2. Ao detectar o acionamento, o firmware executa um efeito de animação.
3. Um número de 1 a 6 é sorteado e desenhado na matriz.
4. Rotinas de teste de cores validam o funcionamento dos LEDs.

### Tecnologias

C · Raspberry Pi Pico SDK · CMake · GPIO e interrupções · PIO para controle dos LEDs NeoPixel (WS2812)

### Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `NeoControlLab.c` | Laço principal, interrupção do botão e sorteio |
| `numeros_neopixel.c/.h` | Desenho dos números de 1 a 6 na matriz |
| `efeito_curva_ar.c/.h` | Efeito visual de transição |
| `testes_cores.c/.h` | Rotinas de teste de cores |
| `CMakeLists.txt` | Configuração de compilação |

### Compilação

Requer Pico SDK, toolchain ARM e CMake. O driver `LabNeoPixel/` (fornecido no material da residência) deve estar na raiz do projeto.

```bash
mkdir build && cd build
cmake ..
make
```

Grave o arquivo `NeoControlLab.uf2` gerado na placa em modo BOOTSEL.

### Contexto

Atividade prática da residência tecnológica EmbarcaTech.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
