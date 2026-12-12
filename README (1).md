# PhysicsLab C

![Linguagem](https://img.shields.io/badge/linguagem-C11-blue)
![Interface](https://img.shields.io/badge/interface-terminal-lightgrey)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

Laboratório de física computacional em C, desenvolvido como projeto educacional para praticar programação, física do Ensino Médio e fundamentos de Engenharia de Controle e Automação.

## Objetivo

Transformar equações de mecânica, eletricidade e oscilações em funções reutilizáveis, com entradas validadas, resultados em unidades do Sistema Internacional e testes automatizados. O programa funciona no terminal, sem dependências externas além da biblioteca padrão de C.

## Funcionalidades

| Módulo | Equação | Resultado |
|---|---|---|
| Velocidade média | v = Δx/t | m/s |
| MRUV | x = x₀ + v₀t + at²/2; v = v₀ + at | m; m/s |
| Segunda lei de Newton | F = ma | N |
| Energia cinética | Ec = mv²/2 | J |
| Energia potencial | Ep = mgh | J |
| Lei de Ohm | R = U/I | Ω |
| Potência elétrica | P = UI | W |
| Pêndulo simples | T = 2π√(L/g) | s |

As equações descrevem modelos idealizados: movimento unidimensional, aceleração constante no MRUV, campo gravitacional uniforme para energia potencial, resistência ôhmica não negativa e pequenas oscilações para o pêndulo. O programa não é destinado a dimensionamento industrial ou uso clínico.

## Estrutura

```text
physicslab-c/
├── .github/workflows/ci.yml  # Integração contínua no GitHub Actions
├── .gitignore
├── docs/
│   ├── FORMULAS.md          # Teoria, unidades e hipóteses
│   └── APRENDIZADO.md       # Guia de estudo e desafios
├── include/physics.h       # Interface pública das funções
├── src/
│   ├── main.c              # Menu e entrada/saída
│   └── physics.c           # Implementação dos cálculos
├── tests/test_physics.c     # Testes unitários
├── LICENSE
├── Makefile
└── README.md
```

## Como executar

### Linux/macOS (GCC ou Clang e Make)

Abra um terminal na pasta do projeto:

```sh
make
make run
make test
```

### Windows (GCC instalado, por exemplo via MinGW-w64)

No PowerShell, dentro da pasta do projeto:

```powershell
gcc -std=c11 -Wall -Wextra -Wpedantic -Iinclude src/main.c src/physics.c -o physicslab.exe -lm
.\physicslab.exe
```

Para compilar e executar os testes no Windows:

```powershell
gcc -std=c11 -Wall -Wextra -Wpedantic -Iinclude tests/test_physics.c src/physics.c -o test_physics.exe -lm
.\test_physics.exe
```

Também é possível usar o compilador C do seu IDE, incluindo `src/main.c`, `src/physics.c` e a pasta `include` na configuração do projeto. Não compile os dois arquivos que contêm `main` no mesmo executável.

## Exemplo de uso

```text
=== PhysicsLab C ===
1. Velocidade media (deslocamento)
2. Movimento com aceleracao constante (MRUV)
3. Forca resultante
4. Energia cinetica
5. Energia potencial gravitacional
6. Resistencia eletrica (Lei de Ohm)
7. Potencia eletrica
8. Periodo de pendulo simples
0. Sair
Escolha: 1
Deslocamento (m): 100
Tempo (s): 5
Resultado: 20 m/s
```

Digite números com ponto decimal (por exemplo, `9.81`). Valores não numéricos, não finitos e dados fora do domínio das fórmulas são tratados pelo programa.

## Testes

O comando `make test` executa verificações de resultados numéricos, valores inválidos, limites físicos, ponteiro nulo e estouro numérico, além de dois testes da interface no terminal. O fluxo GitHub Actions executa a compilação e os testes em pushes e pull requests.

## O que aprendo com este projeto?

- Tipos `double`, `bool`, estruturas `struct` e ponteiros.
- Funções, condicionais, laços, `switch` e modularização.
- Uso de bibliotecas padrão (`stdio.h`, `math.h` e outras).
- Validação de entrada e tratamento de erros.
- Testes com `assert`, compilação e organização de repositório Git.

Leia [o guia de aprendizagem](docs/APRENDIZADO.md) e [a referência de fórmulas](docs/FORMULAS.md).

## Próximas versões (ideias)

- [ ] Conversor de unidades.
- [ ] Lançamento oblíquo e exportação de trajetória para CSV.
- [ ] Associação de resistores em série e paralelo.
- [ ] Simulação de resposta de sistemas massa-mola-amortecedor.
- [ ] Controlador PID simulado.
- [ ] Visualização dos resultados em Python e Matplotlib.

## Licença

MIT. Consulte [LICENSE](LICENSE). Antes de publicar, revise o código, personalize a documentação e confirme que deseja manter essa licença.
