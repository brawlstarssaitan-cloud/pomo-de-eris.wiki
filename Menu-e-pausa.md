# Menu e pausa

## Como o fundo do menu mostra a clínica de verdade?

O menu carrega a cena da clínica **junto** com ele (modo `Additive`) e desliga o que é de jogo (`MenuFundoClinica.cs`):

```csharp
SceneManager.LoadSceneAsync("Clinica", LoadSceneMode.Additive);   // as duas cenas ao mesmo tempo

// quando a clínica termina de carregar:
foreach (GameObject obj in cena.GetRootGameObjects())
{
    bool ehJogador = obj.CompareTag("Player");
    bool temTela = obj.GetComponentInChildren<Canvas>(true) != null;   // barra, avisos...
    bool ehMusica = obj.GetComponent<AudioSource>() != null;
    if (ehJogador || temTela || ehMusica)
        obj.SetActive(false);
}
```

**Por que assim:** um print da clínica atrás do menu ficaria velho toda vez que a clínica mudasse. Carregando a cena de verdade, o menu sempre mostra a clínica atual.

## Como a câmera do menu passeia pela clínica?

Cada "lugar" tem um ponto de começo (`de`), de fim (`para`) e para onde olhar. A cada 5 segundos troca de lugar (`CameraPasseio.cs`):

```csharp
tempo += Time.deltaTime;
if (tempo >= segundosPorLugar)
{
    tempo = 0f;
    atual = (atual + 1) % lugares.Length;   // depois do último, volta pro primeiro
}
Lugar lugar = lugares[atual];
transform.position = Vector3.Lerp(lugar.de, lugar.para, tempo / segundosPorLugar);
transform.LookAt(lugar.olharPara);
```

`Lerp(a, b, t)` = um ponto entre a e b: t = 0 é a, t = 1 é b, t = 0,5 é o meio. O `%` (resto da divisão) faz a lista dar a volta.

**Por que assim:** com Animation ou Timeline, cada lugar seria uma animação separada. Assim, para criar um lugar novo é só adicionar 3 posições no Inspector.

## Como o texto aparece letra por letra?

```csharp
for (float t = 0f; textoBoasVindas.maxVisibleCharacters < textoBoasVindas.textInfo.characterCount; t += Time.deltaTime)
{
    textoBoasVindas.maxVisibleCharacters = (int)(t * letrasPorSegundo);   // 40 letras por segundo
    yield return null;   // espera o próximo quadro
}
```

O texto inteiro já está lá; o `maxVisibleCharacters` só diz quantas letras aparecem. O `yield return null` funciona dentro de uma **corrotina**: uma função que pausa e continua no quadro seguinte, sem travar o jogo.

**Por que assim:** colando letra por letra na string (`texto += letra`), as cores (`<color=...>`) quebram no meio da tag e o texto "pula" de linha enquanto aparece.

## Como a pausa para o jogo?

```csharp
public void Pausar()
{
    Pausado = true;
    Time.timeScale = 0f;                     // o tempo do jogo para
    painel.SetActive(true);
    Cursor.lockState = CursorLockMode.None;  // solta o mouse para clicar
    Cursor.visible = true;
}
```

Com `timeScale = 0`, o `Time.deltaTime` vira 0, então tudo que usa tempo para sozinho. O que não usa tempo (apertar E, clicar na lista) olha a variável `MenuPausa.Pausado`.

**Por que assim:** desligar script por script (jogador, câmera, robô...) seria fácil de esquecer um. O `timeScale` para tudo de uma vez.
