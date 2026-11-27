# Relaxamento Hidro

São 2 rodadas de 30 segundos. A cliente conta o incômodo dela; o jogador escolhe o sal certo e despeja a quantidade certa (até a linha MEDIDA). Ganha quem acerta as duas.

| Escolhendo | Despejando | Na medida |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Hidro%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Hidro%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Hidro%203.png) |

| Sal | Para que serve |
| --- | --- |
| Sal do Himalaia | estresse |
| Sal verde | pele ressecada e manchas |
| Sal de Epsom | dor muscular |
| Sal de lavanda | insônia |
| Sal de eucalipto | respiração |

## Como o jogo sabe em qual pote o jogador clicou?

Os potes são 3D. Um raio sai da câmera passando pelo mouse e vê em qual colisor bate:

```csharp
Ray raio = camMinigame.ScreenPointToRay(Input.mousePosition);
if (Physics.Raycast(raio, out RaycastHit acerto, 100f))
    return acerto.collider.GetComponentInParent<PoteDeSal>();
return null;
```

## Como o sal cai na água?

O pote inclina e liga um **Particle System** na boca dele. Os grãos têm gravidade e somem ao encostar na água:

```csharp
principal.gravityModifier = 1f;                 // os grãos caem
colisao.type = ParticleSystemCollisionType.Planes;
colisao.SetPlane(0, agua);                      // o "chão" dos grãos é a água
colisao.lifetimeLoss = 1f;                      // encostou: some
```

Enquanto o pote está inclinado, a quantidade daquele sal sobe: `quantidade[salEscolhido] += velocidadeDespejar * Time.deltaTime;`.

## Como a água muda de cor?

É a **média das cores dos sais, pesada pela quantidade** de cada um:

```csharp
Color cor = Color.black;
for (int i = 0; i < quantidade.Length; i++)
    cor += Sais[i].Cor * (quantidade[i] / total);
```

Exemplo: 0,3 de sal rosa e 0,1 de sal azul → 75% rosa + 25% azul. Por isso misturar sal errado aparece na cor da água. As ondinhas são uma malha criada por código cujos pontos sobem e descem com seno; cada grão que cai faz uma onda em círculo.

## Como o jogo confere a rodada?

Uma sequência de `if`, do erro mais grave para o acerto. O primeiro que for verdade decide (resumido):

```text
nenhum sal                       → "Nenhum sal!"
nada do sal certo                → "Sal errado!"
outro sal misturado              → "Misturou os sais!"
passou de 1                      → "Transbordou!"
longe demais da linha (> 0,20)   → "Sal demais!" / "Sal de menos!"   (perde)
bem perto da linha (até 0,06)    → "Na medida!"                       (ganha)
o resto                          → "Passou um pouco!"                 (ganha)
```

Exemplo: a linha MEDIDA está em 0,50 e o jogador parou em 0,58 → erro 0,08 → "Passou um pouco!", conta como acerto.

**Por que essa ordem:** sal errado é pior que quantidade errada, então é conferido primeiro. Senão, quem pôs o sal errado na medida certa ouviria "Na medida!".
