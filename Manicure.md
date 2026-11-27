# Manicure

São 5 dedos, 30 segundos cada. Para cada dedo a cliente pede uma cor de fundo e um desenho. Os desenhos fáceis o jogador desenha com o mouse; os difíceis são adesivos (clica e cola). No fim, a nota é a média dos 5 dedos; ganha com 70 ou mais.

| Desenhando | Adesivo perfeito | Resultado |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Manicure%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Manicure%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Manicure%203.png) |

## Como o mouse pinta a unha?

A unha é uma **textura** (imagem de pixels) numa `RawImage`. Pintar é trocar a cor dos pixels em volta do mouse, formando uma bolinha:

```csharp
for (int x = -tamanhoPincel; x <= tamanhoPincel; x++)
    for (int y = -tamanhoPincel; y <= tamanhoPincel; y++)
    {
        if (x * x + y * y > tamanhoPincel * tamanhoPincel)
            continue;                          // fora do círculo
        if (DentroDaUnha(px, py))
            pintura.SetPixel(px, py, corPincel);
    }
```

`x² + y² > raio²` é a conta do círculo (Pitágoras): os laços passam por um quadrado e essa conta joga fora os cantos.

**Se o mouse andar rápido**, a linha ficaria pontilhada (o Unity só avisa a posição uma vez por quadro). Então o script pinta vários pontos entre o lugar anterior e o novo (`TelaDePintura.cs`):

```csharp
int passos = Mathf.CeilToInt(Vector2.Distance(pontoAnterior, ponto));
for (int i = 1; i <= passos; i++)
    Pintar(Vector2.Lerp(pontoAnterior, ponto, i / (float)passos));
```

## Como a tinta não sai da unha?

Uma imagem "molde" tem o formato da unha; pixel transparente no molde = fora da unha (`formaUnha.GetPixel(x, y).a > 0.5f`).

**Por que não uma `Mask` do Unity:** a máscara só esconde o que passa; a tinta continuaria lá por baixo e entraria na nota. Com o molde, a tinta nem existe fora da unha.

## Como o adesivo encaixa no lugar?

```csharp
Vector2 d = ponto - centroDaUnha;
if (d.magnitude < ima)       // perto do centro (12 pixels)?
    d = Vector2.zero;        // "pula" para o lugar certo
```

## Como a nota é calculada?

O jogo olha **pixel por pixel** e separa em dois grupos: pixels do **desenho** e pixels do **fundo**. Em cada grupo conta quantos estão com a cor certa:

```csharp
if (imagemDesenho.GetPixel(x, y).a > 0.5f)        // é pixel do desenho
{
    totalDesenho++;
    if (CorIgual(pintada, Color.white)) certosDesenho++;
}
else                                               // é pixel do fundo
{
    totalFundo++;
    if (CorIgual(pintada, fundoPedido)) certosFundo++;
}
// ...
float media = ((float)certosFundo / totalFundo + (float)certosDesenho / totalDesenho) / 2f;
```

**Exemplo:**

| | Total de pixels | Pintados certo | Acerto |
| --- | --- | --- | --- |
| Fundo | 4000 | 3600 | 90% |
| Desenho | 1000 | 600 | 60% |
| **Nota do dedo** | | | **(90 + 60) / 2 = 75** |

Só pintar o fundo e ignorar o desenho: fundo 100%, desenho 0% → nota 50, perde. **Por isso a nota é a média das duas partes**: como o fundo tem muito mais pixels, contando a unha inteira só o fundo daria 80%.
