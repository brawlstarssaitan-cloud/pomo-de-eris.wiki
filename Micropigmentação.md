# Micropigmentação

A cliente pede um formato de sobrancelha (reta, arqueada, fina ou grossa) e um pigmento (mel, castanho, café ou preto). O jogador desenha fios curtos dentro do contorno tracejado: primeiro a sobrancelha da esquerda, depois a da direita, 25 segundos cada. Ganha com nota 60 ou mais.

| Desenhando | Um lado pronto | As duas perfeitas |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Micropigmentacao%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Micropigmentacao%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Micropigmentacao%203.png) |

## Como o jogo sabe o formato da sobrancelha?

O formato não é uma imagem: é uma **conta** que, para qualquer ponto, diz a distância até a borda da sobrancelha. **Negativo = dentro, positivo = fora:**

```csharp
public static float Distancia(int estilo, int lado, float x, float y)
{
    if (lado == 1) x = 512f - x;   // a direita é o espelho da esquerda

    float t = Mathf.Clamp01((Inicio - x) / (Inicio - Fim));   // 0 = ponta de dentro, 1 = ponta de fora
    float centro = Centro(estilo, t);                          // altura do meio (o arco)
    float meia = Mathf.Lerp(GrossuraInicio[estilo], GrossuraFim[estilo], t);
    return Mathf.Abs(y - centro) - meia;
}
```

Exemplo: o meio da sobrancelha está na altura 160 e a meia-grossura é 10. Um ponto na altura 165 → |165 − 160| − 10 = **−5** (dentro). Na altura 175 → **+5** (fora).

A mesma conta serve para desenhar o contorno tracejado, avisar "Fora do contorno!" e dar a nota.

**Por que assim e não com imagens:** seriam 4 formatos × 2 lados = 8 imagens, e contorno, aviso e nota poderiam discordar. Com uma conta só eles sempre concordam, e o lado direito sai de graça espelhando o `x`.

## Como a pele guarda qual pigmento foi usado?

Além da imagem, cada pixel guarda o **número** do pigmento (`-1` = pele sem nada):

```csharp
if (a > 0.5f) tinta[x, y] = (sbyte)tintaAtual;   // 0 mel, 1 castanho, 2 café, 3 preto
```

**Por que o número e não a cor:** café e preto são parecidos, e onde dois fios se cruzam a cor mistura. Com o número não tem dúvida.

## Como a nota é calculada?

A sobrancelha é dividida em quadradinhos de 6×6 pixels:

```csharp
float preenchido = (float)celulasCheias / celulasContorno;   // quanto do contorno recebeu tinta
float cor        = (float)dentroCorCerta / dentro;           // quanto da tinta dentro é a cor pedida
float saiu       = (float)fora / pintados;                   // quanto da tinta caiu fora
return Mathf.Clamp(Mathf.RoundToInt(preenchido * cor * 100f - saiu * 100f), 0, 100);
```

| Parte | Conta | Resultado |
| --- | --- | --- |
| Preenchimento | 80 de 100 quadradinhos com tinta | 0,80 |
| Cor certa | 900 de 1000 pixels dentro são do pigmento pedido | 0,90 |
| Saiu do contorno | 50 de 1000 pixels caíram fora | 0,05 |
| **Nota do lado** | 0,80 × 0,90 × 100 − 0,05 × 100 | **72 − 5 = 67** |

A nota final é a média dos dois lados.

**Por que quadradinhos:** a pessoa desenha **fios** com espaço entre eles, como na micropigmentação de verdade. Pixel por pixel, só ganharia quem pintasse tudo chapado.

**Por que multiplicar preenchimento × cor:** com a cor toda errada (cor = 0), a nota zera, mesmo com a sobrancelha preenchida.
