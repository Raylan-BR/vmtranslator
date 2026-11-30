# VMTRANSLATOR

Tradutor da linguagem VM do curso **nand2tetris** (projetos 7 e 8) para Assembly **Hack**. Recebe um arquivo `.vm` ou um diretório com vários `.vm` e gera um único `.asm` equivalente, que pode ser executado no CPUEmulator.

Link do Vídeo: [Clique aqui](https://drive.google.com/file/d/1QNtGKrgP6H7V2HBKkCr5QOsyAytgoTEu/view?usp=sharing).

## 1. Integrantes

- **Raylan Bruno Santana Carvalho** — Matrícula: `20260001132`
- **Kauan Guilherme Alves Pinheiro Santos** — Matrícula: `20260001160`

## 2. Pré-requisitos

- **JDK 17 ou superior**, com `JAVA_HOME` apontando para ele
- **Maven 3.9+** (opcional; sem ele, dá para compilar com `javac`, veja a seção 4)

Para conferir:

```bash
java -version
mvn -v
```

## 3. Estrutura do projeto

```
vmtranslator/                        Raiz do projeto
├── pom.xml                          Configuração do Maven (Java 17, JUnit 5)
├── README.md                        Esta documentação
├── src/                             Código-fonte do tradutor
│   ├── Main.java                    Ponto de entrada: lê o(s) .vm e grava o .asm
│   ├── parser/                      Leitura e análise dos comandos VM
│   │   ├── Parser.java              Lê o .vm e separa cada comando em partes
│   │   └── CommandType.java         Tipos de comando (aritmético, push/pop, fluxo e funções)
│   └── codewrite/                   Geração do código Assembly
│       └── CodeWriter.java          Gera o Assembly Hack de cada comando
└── test/                            Testes automatizados e programas de validação
    ├── unit/                        Testes JUnit
    │   ├── ParserTest.java          Testes do Parser
    │   └── CodeWriterTest.java      Testes do CodeWriter e validações oficiais
    └── validation/                  Programas oficiais do nand2tetris (.vm, .tst, .cmp)
        ├── project7/                Projeto 7: aritmética e acesso à memória
        │   ├── StackArithmetic/     Comandos aritméticos e lógicos
        │   │   ├── SimpleAdd/       Soma de duas constantes
        │   │   └── StackTest/       Todas as operações aritméticas, lógicas e comparações
        │   └── MemoryAccess/        Comandos push e pop
        │       ├── BasicTest/       Segmentos local, argument, this, that e temp
        │       ├── PointerTest/     Segmento pointer (THIS e THAT)
        │       └── StaticTest/      Segmento static
        └── project8/                Projeto 8: controle de fluxo e funções
            ├── BasicLoop/           Laço com label e if-goto (soma 1 + ... + n)
            ├── FibonacciSeries/     Série de Fibonacci com goto e if-goto
            ├── SimpleFunction/      function e return com variáveis locais
            ├── NestedCall/          Chamadas de função aninhadas (com bootstrap)
            ├── FibonacciElement/    Fibonacci recursivo em dois arquivos (com bootstrap)
            └── StaticsTest/         static separado por arquivo, em três arquivos (com bootstrap)
```

## 4. Como funciona

O `Main` liga as duas classes principais:

```
arquivo.vm ──► Parser ──► CodeWriter ──► arquivo.asm
```

### Main

A entrada pode ser **um arquivo `.vm`** ou **um diretório**:

1. Se o caminho não existir, o programa mostra um erro e termina com código 1.
2. **Arquivo:** precisa terminar em `.vm`. O `.asm` é criado na mesma pasta, com o mesmo nome (`Xxx.vm` → `Xxx.asm`).
3. **Diretório:** todos os `.vm` da pasta são localizados e **ordenados por nome**, para que a saída seja a mesma em qualquer sistema. Se a pasta não tiver nenhum `.vm`, dá erro. O resultado é **um único** `.asm` dentro da pasta, com o nome dela (`Pasta/` → `Pasta/Pasta.asm`).
4. Um só `CodeWriter` traduz os arquivos em sequência. Antes de cada um, o `Main` chama `setFileName()` com o nome do arquivo (sem `.vm`). Assim, `static 0` vira `Class1.0` em `Class1.vm` e `Class2.0` em `Class2.vm`, sem misturar variáveis de arquivos diferentes.
5. Se existir um `Sys.vm`, o programa é completo: o `Main` chama `writeInit()` antes de tudo, gerando o **bootstrap** (`SP = 256` e `call Sys.init 0`). Programas sem `Sys.vm` (os testes do projeto 7, BasicLoop, FibonacciSeries e SimpleFunction) saem sem bootstrap, porque os scripts `.tst` deles já inicializam a memória.
6. Cada comando lido pelo `Parser` é repassado ao método correspondente do `CodeWriter` (aritmético, `push`/`pop`, `label`/`goto`/`if-goto`, `function`/`call`/`return`).

### Parser

- Lê o arquivo linha a linha e ignora linhas vazias e comentários (`//`).
- `advance()` passa para o próximo comando.
- `commandType()` diz o tipo do comando, `arg1()` devolve o primeiro argumento e `arg2()` o segundo:

| Comando | Tipo | `arg1()` | `arg2()` |
|---|---|---|---|
| `add`, `sub`, `neg`, `eq`, `gt`, `lt`, `and`, `or`, `not` | `C_ARITHMETIC` | a própria operação | — |
| `push segmento i` / `pop segmento i` | `C_PUSH` / `C_POP` | o segmento | o índice |
| `label X` / `goto X` / `if-goto X` | `C_LABEL` / `C_GOTO` / `C_IF` | o nome do rótulo | — |
| `function F n` | `C_FUNCTION` | o nome da função | nº de variáveis locais |
| `call F n` | `C_CALL` | o nome da função | nº de argumentos |
| `return` | `C_RETURN` | — | — |

Chamar `arg1()` ou `arg2()` em um comando que não tem esse argumento (marcado com —) lança `IllegalStateException`.

### CodeWriter

A VM é uma máquina de pilha. O ponteiro da pilha (`SP`) fica em `RAM[0]` e aponta para a próxima posição livre.

**Comandos aritméticos e lógicos** (`writeArithmetic`):

- **Binários** (`add`, `sub`, `and`, `or`): desempilham `y` (topo) e operam com `x` (logo abaixo). O resultado fica no lugar de `x`. O `sub` calcula `x - y`.
- **Unários** (`neg`, `not`): alteram o topo da pilha direto.
- **Comparações** (`eq`, `gt`, `lt`): deixam `-1` na pilha se a condição for verdadeira e `0` se for falsa. Cada comparação gera um rótulo único (`COMP_TRUE_0`, `COMP_TRUE_1`, …), para que os saltos não se confundam.

**Acesso à memória** (`writePush` / `writePop`), seguindo o mapeamento da RAM Hack:

| Segmento | Endereço |
|---|---|
| `constant` | Não é memória: o próprio número é empilhado (não existe `pop constant`) |
| `local` | `RAM[LCL] + i` (`LCL` = `RAM[1]`) |
| `argument` | `RAM[ARG] + i` (`ARG` = `RAM[2]`) |
| `this` | `RAM[THIS] + i` (`THIS` = `RAM[3]`) |
| `that` | `RAM[THAT] + i` (`THAT` = `RAM[4]`) |
| `pointer` | `pointer 0` = `THIS`, `pointer 1` = `THAT` |
| `temp` | `RAM[5 + i]`, com `i` de 0 a 7 |
| `static` | Variável Assembly `Arquivo.i` (ex.: `StaticTest.3`), alocada pelo montador a partir de `RAM[16]` |

No `pop` para `local`, `argument`, `this` e `that`, o endereço de destino é calculado antes e guardado em **R13**. Isso é necessário porque o registrador `D` vai ser ocupado pelo valor desempilhado.

**Controle de fluxo** (`writeLabel` / `writeGoto` / `writeIf`):

| Comando | Assembly gerado |
|---|---|
| `label X` | `(Funcao$X)` |
| `goto X` | `@Funcao$X` e `0;JMP` (salto sempre) |
| `if-goto X` | desempilha o topo em `D`, depois `@Funcao$X` e `D;JNE` (salta se o valor for diferente de zero) |

Os rótulos levam o nome da função corrente como prefixo (`Funcao$X`), para que um `LOOP` em duas funções diferentes não gere o mesmo símbolo. Fora de qualquer função, o prefixo é fixo: `Global` (ex.: `Global$LOOP`). Como nomes de função Jack sempre têm ponto (`Classe.metodo`), `Global` nunca colide com eles.

**Funções** (`writeFunction` / `writeCall` / `writeReturn`):

- **`function F n`**: declara o rótulo `(F)`, passa a usar `F` como prefixo dos rótulos internos e empilha `n` zeros (as variáveis locais começam em 0).
- **`call F n`**: monta o *frame* da função chamadora e salta para `F`:
  1. empilha o endereço de retorno, um rótulo único `Funcao$ret.N`;
  2. empilha `LCL`, `ARG`, `THIS` e `THAT` da chamadora;
  3. `ARG = SP - 5 - n` (aponta para o primeiro argumento);
  4. `LCL = SP`;
  5. `goto F`, seguido da declaração `(Funcao$ret.N)`.
- **`return`**: desfaz o frame e volta para a chamadora:
  1. `FRAME = LCL`, guardado em **R13**;
  2. `RET = *(FRAME - 5)`, guardado em **R14**. Isso precisa vir antes do passo 3: numa função com 0 argumentos, `*ARG` é a mesma posição do endereço de retorno e seria sobrescrito;
  3. `*ARG = pop()` (o valor de retorno fica no topo da pilha da chamadora);
  4. `SP = ARG + 1`;
  5. restaura `THAT`, `THIS`, `ARG` e `LCL` a partir de `FRAME - 1` … `FRAME - 4`;
  6. `goto RET`.

**Bootstrap** (`writeInit`): coloca `SP = 256` e faz `call Sys.init 0`. Deve ir no começo do `.asm` de programas completos (os que têm `Sys.vm`).

Sem o bootstrap, o tradutor **não inicializa** `SP`, `LCL`, `ARG`, `THIS` nem `THAT`. Nesse caso, quem define esses valores são os scripts `.tst`.

## 5. Rodando os testes

### Windows (PowerShell)

Na raiz do projeto:

```powershell
mvn test
```

Quando tudo passa, o fim da saída mostra `Tests run: ..., Failures: 0, Errors: 0` e `BUILD SUCCESS`.

Para rodar só uma classe ou um único teste:

```powershell
mvn test -Dtest=CodeWriterTest
mvn test -Dtest=CodeWriterTest#validacaoOficialBasicTest
```

O que os testes cobrem:

- **`ParserTest`**: comentários e espaços, todos os comandos aritméticos, de fluxo e de função, rejeição de comandos desconhecidos e leitura de todos os `.vm` oficiais do projeto 8.
- **`CodeWriterTest`**: gera o Assembly e o executa num pequeno simulador Hack dentro do próprio teste, conferindo a RAM com os valores dos `.cmp`. Cobre aritmética, `push`/`pop` em cada segmento, rótulos e `if-goto`, `function`/`call`/`return`, o bootstrap e **todas** as validações oficiais: SimpleAdd, StackTest, BasicTest, PointerTest, StaticTest, BasicLoop, FibonacciSeries e SimpleFunction. NestedCall, FibonacciElement e StaticsTest são testados rodando o próprio `Main` sobre o diretório (isso gera o `.asm` dentro da pasta do teste).

### Linux

Na raiz do projeto, os comandos são os mesmos:

```bash
mvn test
mvn test -Dtest=CodeWriterTest
```

## 6. Gerando o arquivo `.asm`

O tradutor recebe **o caminho de um arquivo `.vm` ou de um diretório** (veja a seção 4). Existem vários programas de teste em `test/validation/project7/`, e cada um precisa ser traduzido separadamente. Nos comandos abaixo o exemplo usa o **BasicTest**, mas **esse caminho muda** conforme o teste que você quer gerar:

| Teste | Caminho do `.vm` |
|---|---|
| SimpleAdd | `test/validation/project7/StackArithmetic/SimpleAdd/SimpleAdd.vm` |
| StackTest | `test/validation/project7/StackArithmetic/StackTest/StackTest.vm` |
| BasicTest | `test/validation/project7/MemoryAccess/BasicTest/BasicTest.vm` |
| PointerTest | `test/validation/project7/MemoryAccess/PointerTest/PointerTest.vm` |
| StaticTest | `test/validation/project7/MemoryAccess/StaticTest/StaticTest.vm` |

### Windows (PowerShell)

**Com Maven:**

```powershell
mvn compile exec:java "-Dexec.args=test/validation/project7/MemoryAccess/BasicTest/BasicTest.vm"
```

**Sem Maven:**

```powershell
javac -d out src/Main.java src/parser/*.java src/codewrite/*.java
java -cp out Main test/validation/project7/MemoryAccess/BasicTest/BasicTest.vm
```

Nos dois casos, o `.asm` é criado **na mesma pasta do `.vm`**, com o mesmo nome:

```
Gerado: test\validation\project7\MemoryAccess\BasicTest\BasicTest.asm
```

### Linux

**Com Maven:**

```bash
mvn compile exec:java -Dexec.args=test/validation/project7/MemoryAccess/BasicTest/BasicTest.vm
```

**Sem Maven:**

```bash
javac -d out src/Main.java src/parser/*.java src/codewrite/*.java
java -cp out Main test/validation/project7/MemoryAccess/BasicTest/BasicTest.vm
```

### Traduzindo um diretório

Basta passar o caminho da pasta no lugar do `.vm`. Por exemplo, o **StaticsTest** tem `Class1.vm`, `Class2.vm` e `Sys.vm`:

```bash
java -cp out Main test/validation/project8/StaticsTest
```

```
Gerado: test\validation\project8\StaticsTest\StaticsTest.asm (com bootstrap)
```

### Programas do projeto 8

Os programas que têm um único `.vm` e não usam funções podem ser passados como arquivo. Os que têm `Sys.vm` devem ser passados **como diretório**, porque o `.tst` espera um `.asm` com o nome da pasta (o NestedCall, por exemplo, só tem `Sys.vm`, mas o `.tst` carrega `NestedCall.asm`).

| Teste | Arquivos `.vm` | Caminho a passar | Situação |
|---|---|---|---|
| BasicLoop | `BasicLoop.vm` | `test/validation/project8/BasicLoop/BasicLoop.vm` | ✅ Funciona |
| FibonacciSeries | `FibonacciSeries.vm` | `test/validation/project8/FibonacciSeries/FibonacciSeries.vm` | ✅ Funciona |
| SimpleFunction | `SimpleFunction.vm` | `test/validation/project8/SimpleFunction/SimpleFunction.vm` | ✅ Funciona |
| NestedCall | `Sys.vm` | `test/validation/project8/NestedCall` | ✅ Funciona (com bootstrap) |
| FibonacciElement | `Main.vm`, `Sys.vm` | `test/validation/project8/FibonacciElement` | ✅ Funciona (com bootstrap) |
| StaticsTest | `Class1.vm`, `Class2.vm`, `Sys.vm` | `test/validation/project8/StaticsTest` | ✅ Funciona (com bootstrap) |

Exemplo, com os mesmos comandos das seções anteriores:

```bash
java -cp out Main test/validation/project8/BasicLoop/BasicLoop.vm
java -cp out Main test/validation/project8/FibonacciElement
```


## 7. Resultados esperados

Depois de traduzir um programa e executar o `.asm` no CPUEmulator com o `.tst` correspondente, a RAM deve ficar com os valores abaixo. Eles vêm dos arquivos `.cmp` oficiais, e o CPUEmulator compara tudo automaticamente: se bater, ele mostra *"End of script - Comparison ended successfully"*.

### Projeto 7

| Programa | O que verifica | Resultado esperado na RAM |
|---|---|---|
| SimpleAdd | `push constant` e `add` | `SP` (RAM[0]) = 257 e RAM[256] = 15 (7 + 8) |
| StackTest | Operações aritméticas, lógicas e comparações | `SP` = 266; RAM[256..265] = -1, 0, 0, 0, -1, 0, -1, 0, 0, -91 (verdadeiro = -1, falso = 0) |
| BasicTest | `push`/`pop` em `local`, `argument`, `this`, `that` e `temp` | RAM[256] = 472, RAM[300] = 10, RAM[401] = 21, RAM[402] = 22, RAM[3006] = 36, RAM[3012] = 42, RAM[3015] = 45, RAM[11] = 510 |
| PointerTest | Segmento `pointer` alterando `THIS` e `THAT` | RAM[256] = 6084, `THIS` (RAM[3]) = 3030, `THAT` (RAM[4]) = 3040, RAM[3032] = 32, RAM[3046] = 46 |
| StaticTest | Segmento `static` | RAM[256] = 1110 |

### Projeto 8

| Programa | O que verifica | Resultado esperado na RAM |
|---|---|---|
| BasicLoop | Laço com `label` e `if-goto`, somando 1 + 2 + 3 | `SP` = 257 e RAM[256] = 6 |
| FibonacciSeries | `goto` e `if-goto` gerando os 6 primeiros termos de Fibonacci | RAM[3000..3005] = 0, 1, 1, 2, 3, 5 |
| SimpleFunction | `function` com variáveis locais e `return` | `SP` = 311, `LCL` = 305, `ARG` = 300, `THIS` = 3010, `THAT` = 4010 (ponteiros da chamadora restaurados) e RAM[310] = 1196 (valor de retorno) |
| NestedCall | `call`/`return` aninhados e bootstrap | `SP` = 261, `LCL` = 261, `ARG` = 256, `THIS` = 4000, `THAT` = 5000, RAM[5] = 135, RAM[6] = 246 |
| FibonacciElement | Recursão entre dois arquivos (`Main.vm` e `Sys.vm`) com bootstrap | `SP` = 262 e RAM[261] = 3 (fibonacci(4)) |
| StaticsTest | `static` separado por arquivo (`Class1.vm` e `Class2.vm`) com bootstrap | `SP` = 263, RAM[261] = -2 (6 - 8, do `Class1`) e RAM[262] = 8 (23 - 15, do `Class2`) |

Os mesmos valores são conferidos pelos testes do `CodeWriterTest` (seção 5), então `mvn test` passando significa que todos os programas acima produzem o resultado esperado.

## 8. Funcionalidades implementadas

- [x] Leitura de um arquivo `.vm` ou de um diretório com vários `.vm` (saída única `.asm`)
- [x] Remoção de comentários (inteiros e no fim da linha), linhas vazias e espaços extras
- [x] Rejeição de comandos desconhecidos e de segmentos inválidos (com exceção)
- [x] Comandos aritméticos e lógicos: `add`, `sub`, `neg`, `and`, `or`, `not`
- [x] Comparações `eq`, `gt`, `lt`, com rótulos únicos por comparação
- [x] `push`/`pop` em todos os segmentos: `constant`, `local`, `argument`, `this`, `that`, `pointer`, `temp`, `static`
- [x] `static` separado por arquivo (`Arquivo.i`)
- [x] Controle de fluxo: `label`, `goto`, `if-goto`, com rótulos no escopo da função (`Funcao$X`)
- [x] Funções: `function`, `call` e `return`, com endereços de retorno únicos
- [x] Bootstrap (`SP = 256` e `call Sys.init 0`) gerado automaticamente quando existe `Sys.vm`

## 9. Resultado dos testes

Resultado de `mvn test`: **41 testes, 41 passaram, 0 falharam**.

### Validações oficiais (nand2tetris)

| Projeto | Programa | Teste | Resultado |
|---|---|---|---|
| 7 | SimpleAdd | `validacaoOficialSimpleAdd` | ✅ Passou |
| 7 | StackTest | `validacaoOficialStackTest` | ✅ Passou |
| 7 | BasicTest | `validacaoOficialBasicTest` | ✅ Passou |
| 7 | PointerTest | `validacaoOficialPointerTest` | ✅ Passou |
| 7 | StaticTest | `validacaoOficialStaticTest` | ✅ Passou |
| 8 | BasicLoop | `validacaoOficialBasicLoop` | ✅ Passou |
| 8 | FibonacciSeries | `validacaoOficialFibonacciSeries` | ✅ Passou |
| 8 | SimpleFunction | `validacaoOficialSimpleFunction` | ✅ Passou |
| 8 | NestedCall | `validacaoOficialNestedCall` | ✅ Passou |
| 8 | FibonacciElement | `validacaoOficialFibonacciElement` | ✅ Passou |
| 8 | StaticsTest | `validacaoOficialStaticsTest` | ✅ Passou |

### `ParserTest`

| Teste | Resultado |
|---|---|
| `deveIgnorarArquivoVazioOuApenasComentarios` | ✅ Passou |
| `deveLimparComentariosInlineEEspacosIrregulares` | ✅ Passou |
| `deveProcessarSequenciaCompletaComLixoNoFinal` | ✅ Passou |
| `deveReconhecerTodosOsComandosAritmeticosELogicos` | ✅ Passou |
| `deveReconhecerComandosDeFluxoDePrograma` | ✅ Passou |
| `deveReconhecerComandosDeFuncao` | ✅ Passou |
| `deveRejeitarComandoDesconhecido` | ✅ Passou |
| `deveExtrairArgumentosDoBasicLoop` | ✅ Passou |
| `deveExtrairArgumentosDoSimpleFunction` | ✅ Passou |
| `deveExtrairArgumentosDeFuncoesECallsDoStaticsTest` | ✅ Passou |
| `deveLerTodosOsArquivosOficiaisDoProject08` | ✅ Passou |

### `CodeWriterTest` (unitários)

| Teste | Resultado |
|---|---|
| `operacoesBinariasRespeitamOrdemDosOperandos` | ✅ Passou |
| `operacoesUnariasNaoAlteramSP` | ✅ Passou |
| `comparacoesRetornamMenosUmOuZero` | ✅ Passou |
| `cadaComparacaoGeraRotuloUnico` | ✅ Passou |
| `comandoInvalidoLancaExcecao` | ✅ Passou |
| `pushEPopEmCadaSegmento` | ✅ Passou |
| `segmentosInvalidosLancamExcecao` | ✅ Passou |
| `naoInicializaPonteiros` | ✅ Passou |
| `rotulosForaDeFuncaoUsamPrefixoFixo` | ✅ Passou |
| `rotulosDeFuncoesDiferentesNaoColidem` | ✅ Passou |
| `ifGotoDesempilhaESaltaSomenteSeDiferenteDeZero` | ✅ Passou |
| `functionInicializaVariaveisLocaisComZero` | ✅ Passou |
| `functionComZeroVariaveisGeraApenasRotuloENaoAlteraPilha` | ✅ Passou |
| `functionAtualizaEscopoDeRotulosInternos` | ✅ Passou |
| `callSalvaFrameReposicionaPonteirosESaltaParaFuncao` | ✅ Passou |
| `callSemArgumentosReposicionaARGParaMesmoEnderecoDeLCL` | ✅ Passou |
| `multiplasChamadasGeramEnderecosDeRetornoExclusivos` | ✅ Passou |
| `cicloCompletoCallFunctionReturnFuncionaComZeroArgumentos` | ✅ Passou |
| `initInicializaSPEChamaSysInit` | ✅ Passou |
