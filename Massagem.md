# Massagem

Bolinhas rosas (os pontos de tensão da cliente) aparecem; clicar nelas dá pontos. As vermelhas com X tiram pontos. Meta: 100 pontos em 30 segundos.

| Jogando | Acertando | Vitória |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Massagem%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Massagem%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Massagem%203.png) |

| Ação | Pontos |
| --- | --- |
| Clicar numa rosa | +10 |
| Clicar numa vermelha | -15 |
| Deixar uma rosa sumir | -5 |
| Clicar no fundo (fora das bolinhas) | -5 |

## Como as bolinhas nascem?

Um cronômetro conta para trás; quando chega em 0, nasce uma bolinha e ele volta para 0,8 segundo:

```csharp
tempoAteProximaBolinha -= Time.deltaTime;
if (tempoAteProximaBolinha <= 0f && bolinhasNaTela < maximoNaTela)   // no máximo 4 na tela
{
    CriarBolinha();
    tempoAteProximaBolinha = intervaloEntreBolinhas;
}
```

Criar é copiar uma bolinha modelo escondida na cena:

```csharp
GameObject nova = Instantiate(bolinhaPrefab, areaMassagem);   // copia a modelo
((RectTransform)nova.transform).anchoredPosition = lugar;
nova.SetActive(true);
bool ruim = Random.value < chanceBolinhaRuim;   // 0.3 = 30% de chance de ser vermelha
nova.GetComponent<Bolinha>().Iniciar(this, tempoBolinha, ruim);
```

**Por que sorteado e não em lugares fixos:** o jogador decoraria. O limite de 4 na tela impede virar uma chuva impossível de acompanhar.

## Como elas não nascem uma em cima da outra?

```csharp
for (int tentativa = 0; tentativa < 12; tentativa++)
{
    pos.x = Random.Range(...);   // longe das bordas e do placar
    pos.y = Random.Range(...);
    if (LugarLivre(pos, tamanhoBolinha))
        break;
}
```

`LugarLivre` confere se a distância até cada bolinha é maior que 1,5 vez o tamanho dela. **Por que até 12 vezes e não "até achar":** com a tela cheia, "até achar" poderia nunca acabar e travar o jogo.

## Como o jogo sabe que o jogador clicou numa bolinha?

```csharp
public class Bolinha : MonoBehaviour, IPointerClickHandler
{
    public void OnPointerClick(PointerEventData eventData)   // o Unity chama sozinho no clique
    {
        if (ruim) gerenciador.ClicouBolinhaRuim();
        else      gerenciador.AcertouBolinha();
    }
}
```

O clique no fundo funciona igual, com o script `CliqueNoFundo`. Como a bolinha está na frente, o clique nela não chega no fundo.

## Como o anel esvazia?

```csharp
float restante = 1f - tempo / tempoDeVida;   // 1 = acabou de nascer, 0 = acabou o tempo
anel.fillAmount = restante;                    // Image do tipo "Filled"
anel.color = EstiloJogo.CorDoTempo(restante);  // verde -> amarelo -> vermelho
```

## Como os pontos são contados?

A bolinha só **avisa** o que aconteceu; quem conta é o gerente:

```csharp
void MudarPontos(int quanto)
{
    pontos = Mathf.Max(0, pontos + quanto);   // nunca fica negativo
    AtualizarPlacar();
    Sons.Tocar(quanto > 0 ? "Acerto" : "Erro");
}
```

**Por que separar "bolinha" de "gerente":** a `Bolinha` só cuida da animação dela, e o placar fica num lugar só.
