# Bronzeamento

A cliente pede um tom (dourado, moreno ou chocolate). Segurando o mouse, o jogador passa o aerógrafo (um quadrado vermelho) devagar pelas costas. Cada ponto vai do tom de pele normal até o tom pedido.

| Começando | Quase pronto | Perfeito |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Bronzeamento%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Bronzeamento%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Bronzeamento%203.png) |

## Como o mouse acha o ponto nas costas?

Um plano invisível deitado nas costas e o raio da câmera passando pelo mouse (`Formas3D.MouseNoPlano`). Depois o ponto vira um pixel da textura:

```csharp
int centroX = Mathf.RoundToInt(((ponto.x - costas.position.x) / tamanhoCostas.x + 0.5f) * pintura.width);
```

"Quanto andei desde o meio das costas, dividido pela largura" dá -0,5 a 0,5; somando 0,5 fica de 0 a 1; vezes a largura da imagem vira o pixel.

## Como o bronze fica aos poucos?

Cada pixel guarda "quanto já bronzeou", de 0 a 1:

```csharp
bronze[x, y] = Mathf.Min(1f, bronze[x, y] + velocidadePintura * Time.deltaTime);
pintura.SetPixel(x, y, Color.Lerp(PeleNormal, tomPedido, bronze[x, y]));
```

O `Time.deltaTime` faz o bronze subir na mesma velocidade em qualquer computador. A cor é a mistura (`Lerp`) entre a pele e o tom: 0 = pele, 1 = tom pedido.

**Por que assim e não pintar direto com a cor final:** passar o mouse rápido já resolveria. Guardando um valor por pixel, tem que passar devagar e cobrir tudo, como o aerógrafo de verdade.

## Como calcula a porcentagem?

```csharp
for (int x = 0; x < pintura.width; x++)
    for (int y = 0; y < pintura.height; y++)
        if (ehCostas[x, y] && bronze[x, y] >= 0.95f)
            prontos++;
return prontos * 100 / totalCostas;
```

Exemplo: as costas têm 10.000 pixels e 6.500 estão prontos → 65%. O formato das costas (largo no ombro, fino na cintura) é uma conta que diz se cada pixel é costas ou maca; os pixels da maca não contam.
