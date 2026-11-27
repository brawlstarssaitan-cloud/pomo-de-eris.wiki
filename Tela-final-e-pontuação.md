# Tela final e pontuação

A aprovação da Lana começa em 50 e cada minigame soma **+10 se ganhar** ou **−10 se perder**.

| Vitórias | Aprovação final | Reação da Lana |
| --- | --- | --- |
| 6 | 100 | feliz: "amou o atendimento e já quer voltar" |
| 5 | 90 | feliz |
| 4 | 70 | feliz |
| 3 | 50 | normal: "gostou, mas alguns procedimentos podiam ser melhores" |
| 2 | 30 | triste: "não saiu muito feliz" |
| 0 ou 1 | 0 a 10 | triste |

## Como o jogo sabe que acabou?

Toda vez que a clínica abre (o jogador voltou de um minigame), a tela final confere a lista:

```csharp
static readonly int[] NaLista = { 0, 1, 2, 4, 5, 6 };   // o 3 (corte) fica de fora

bool TodosFeitos()
{
    foreach (int numero in NaLista)
        if (!Procedimentos.concluidos[numero])
            return false;      // achou um que falta
    return true;
}
```

Se acabou, espera 2,5 segundos (para a barra terminar de animar), para o jogador, mostra o mouse e a tela aparece aos poucos, com o resultado de cada procedimento (ÓTIMO! ou PODIA MELHORAR).

## Por que 34 e 67?

As três faixas (triste abaixo de 34, normal até 66, feliz a partir de 67) dividem a barra de 0 a 100 em três partes iguais — as mesmas da barra da clínica. Assim a carinha da barra e a do final sempre combinam.

## Por que +10/−10?

No começo era +30/−20, e com duas vitórias já chegava em 100, tirando a importância dos outros minigames. Com +10/−10 cada procedimento pesa igual.
