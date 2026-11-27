# Tela do Mab (antes de cada minigame)

Antes de todo minigame, o Mab explica três coisas: **como jogar**, **para que serve** o procedimento e **como fazer com segurança**. É aqui que o jogo apresenta cada serviço da clínica.

## Como o minigame espera o jogador ler a explicação?

```csharp
void Awake()   // roda antes do Start de todo mundo
{
    if (!Opcoes.MostrarDicas)        // opção desligada: pula esta tela
    {
        gameObject.SetActive(false);
        return;
    }
    minigame.enabled = false;        // desliga o script do minigame
    textoFala.maxVisibleCharacters = 0;
}

public void Comecar()   // botão COMEÇAR
{
    int total = textoFala.textInfo.characterCount;
    if (textoFala.maxVisibleCharacters < total)   // ainda escrevendo? mostra tudo
    {
        tempo = total / letrasPorSegundo;
        return;
    }
    gameObject.SetActive(false);
    minigame.enabled = true;                       // agora o jogo começa
}
```

Um script desligado não roda o `Start` nem o `Update`: o cronômetro não anda enquanto o jogador lê. Ao lado, um print do minigame com um "dedo" que anda entre pontos mostra onde clicar.

**Por que assim e não `Time.timeScale = 0`:** pausar o tempo também pararia o texto e o dedo, que usam o tempo. Desligando só o script do minigame, a tela do Mab continua animando. O mesmo script serve para os 6 minigames; só mudam o texto e os pontos do dedo no Inspector.
