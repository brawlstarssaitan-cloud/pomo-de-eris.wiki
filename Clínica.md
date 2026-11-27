# Clínica

A clínica é o "mapa" do jogo: o jogador anda livre e escolhe a ordem dos procedimentos.

## Como o jogador anda?

```csharp
// frente e direita da câmera, mas "deitadas" no chão
Vector3 frente = cameraTransform.forward;
Vector3 direita = cameraTransform.right;
frente.y = 0f;
direita.y = 0f;

Vector3 direcao = (frente.normalized * Input.GetAxisRaw("Vertical") +      // W/S
                   direita.normalized * Input.GetAxisRaw("Horizontal"))    // A/D
                   .normalized;

if (controller.isGrounded && velocidadeVertical < 0f)
    velocidadeVertical = -2f;                        // no chão: só um pouquinho pra baixo
velocidadeVertical += gravidade * Time.deltaTime;    // no ar: vai caindo mais rápido

Vector3 movimento = direcao * velocidade;
movimento.y = velocidadeVertical;
controller.Move(movimento * Time.deltaTime);
```

O W anda para onde a câmera olha. Zerar o `y` faz com que, olhando para o chão, o W não "entre" no chão. O `.normalized` faz andar na diagonal ter a mesma velocidade de andar reto.

**Por que `CharacterController` e não `Rigidbody`:** com física, o jogador escorrega, pode ser empurrado e tombar. O `CharacterController` já bate nas paredes e sobe degraus sem física complicada.

## Como a câmera se movimenta?

```csharp
float velocidade = sensibilidade * Mathf.Lerp(0.5f, 1.5f, Opcoes.SensibilidadeMouse);
float mouseX = Input.GetAxis("Mouse X") * velocidade * Time.deltaTime;
float mouseY = Input.GetAxis("Mouse Y") * velocidade * Time.deltaTime;

rotacaoVertical = Mathf.Clamp(rotacaoVertical - mouseY, -80f, 80f);
transform.localRotation = Quaternion.Euler(rotacaoVertical, 0f, 0f);  // só a câmera: cima/baixo

jogador.Rotate(Vector3.up * mouseX);                                  // o corpo todo: lados
```

- Mouse para os lados gira o **jogador inteiro**: a frente do jogador é sempre a frente da câmera.
- Mouse para cima/baixo gira **só a câmera**; se girasse o corpo, o jogador deitaria.
- O `Clamp(-80, 80)` impede a câmera de virar de cabeça para baixo.

**Por que assim e não Cinemachine:** o Cinemachine é uma câmera pronta, cheia de opções; este script tem 10 linhas e dá para explicar cada uma.

## Como o robô anda sem animação pronta?

O modelo veio do Blender com ossos. O script gira alguns ossos com um seno quando o jogador se mexe (`AnimacaoRobo.cs`):

```csharp
andando = Mathf.MoveTowards(andando, velocidade.magnitude > 0.5f ? 1f : 0f, Time.deltaTime * 4f);
fase += Time.deltaTime * velocidadePasso * andando;
float passo = Mathf.Sin(fase) * andando;   // vai de -1 a 1

Girar(coxaE, lado, -anguloPerna * passo);  // perna esquerda pra frente...
Girar(coxaD, lado,  anguloPerna * passo);  // ...e a direita pra trás
Girar(bracoE, lado, anguloBraco * passo);  // braços ao contrário das pernas
```

O seno sobe e desce sozinho entre -1 e 1, igual uma perna indo e voltando. O robô fica numa camada que a câmera não desenha: faz sombra, mas o jogador não vê o próprio corpo por dentro.

## Como o jogo sabe que o jogador está perto de um minigame?

```csharp
bool JogadorDentro()
{
    Vector3 maisPerto = tamanhoDoObjeto.ClosestPoint(jogador.position);   // ponto da "caixa" do móvel mais perto
    maisPerto.y = jogador.position.y;                                     // ignora a altura
    return Vector3.Distance(maisPerto, jogador.position) < distanciaParaAparecer;
}
```

`tamanhoDoObjeto` é uma caixa invisível que envolve o móvel inteiro. Perto: aparece o APERTE E e a luz fica mais forte. Apertando E, o jogo guarda onde o jogador estava e abre a cena do minigame.

**Por que assim e não um trigger:** cada móvel tem um tamanho, e o trigger teria que ser ajustado na mão em cada um. Medindo a distância até a caixa, funciona com qualquer modelo.

## Como o jogador volta no mesmo lugar e cada minigame só abre uma vez?

A posição fica numa variável `static` (sobrevive à troca de cena). E no `Start` de cada zona:

```csharp
if (Procedimentos.concluidos[procedimento])
{
    if (luz != null) luz.enabled = false;
    if (faiscas != null) faiscas.SetActive(false);
    enabled = false;   // desliga o script: o APERTE E nunca mais aparece
}
```

## Como a lista risca o que já foi feito?

```csharp
if (textos[i] != null && Procedimentos.concluidos[i])
{
    textos[i].text = "<s>" + textos[i].text + "</s>";   // <s> = riscado no TextMeshPro
    textos[i].color = corConcluido;
}
```

## Como a barra de aprovação anima?

```csharp
valorNaTela = Mathf.MoveTowards(valorNaTela, AprovacaoCliente.Valor, Time.deltaTime * 15f);
preenchimento.anchorMax = new Vector2(valorNaTela / 100f, 1f);   // 50 -> metade da barra
texto.text = "Aprovação da Lana: " + Mathf.RoundToInt(valorNaTela) + "%";
```

Ao voltar de um minigame, a barra começa no valor de antes e anda até o novo; a cor (vermelho, amarelo, verde) e a carinha mudam em três faixas.

## Como a Lana escolhe o que falar?

```csharp
string Frase()
{
    int ultimo = Procedimentos.ultimo;
    if (ultimo < 0)
        return "Oi! Hoje é meu dia de beleza!";
    bool foiBem = Procedimentos.listaAprovacao[ultimo] > 0;   // +10 = foi bem
    return foiBem ? frasesBoas[ultimo] : frasesRuins[ultimo];
}
```

Quando o jogador chega perto, ela vira devagar para ele (`Quaternion.Slerp`), acena girando os ossos do braço e mostra um balão de texto 3D.

**Por que assim:** o jogador não vê quanto de aprovação ganhou em cada minigame, mas precisa de um retorno. A fala da cliente dá esse retorno de um jeito natural.
