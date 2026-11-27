# Peças comuns (o jogo inteiro)

## Como o jogo lembra o que já foi feito quando troca de cena?

Quando o Unity troca de cena (clínica → minigame → clínica), tudo que estava na cena é apagado. Então o progresso fica numa variável `static`, que não pertence a nenhuma cena (`Procedimentos.cs`):

```csharp
public static bool[] concluidos = new bool[7];   // 0 Massagem, 1 Manicure, 2 Depilação, 4 Bronze, 5 Hidro, 6 Micro
public static int ultimo = -1;                   // o último feito (a Lana comenta)

public static void Atualizar(int minigame, int aprovacao)
{
    concluidos[minigame] = true;
    listaAprovacao[minigame] = aprovacao;
    ultimo = minigame;
}
```

A aprovação da cliente funciona igual (`AprovacaoCliente.Valor`, de 0 a 100, começa em 50).

**Por que assim e não de outro jeito:**

- **Não** usamos `DontDestroyOnLoad` num objeto: dá certo, mas o objeto pode duplicar quando a cena carrega de novo.
- **Não** usamos `PlayerPrefs` (que salva no computador): o progresso deve zerar quando o jogo fecha, e `static` já faz isso sozinho.
- O número 3 era o Corte de Cabelo, que saiu do jogo; ficou reservado para não bagunçar a ordem.

## Como todo minigame termina do mesmo jeito?

Todo minigame "herda" do `MinigameBase` (`public class ManicureMinigame : MinigameBase`). Assim todos ganham a mesma função de terminar:

```csharp
protected void Terminar(int procedimento, bool venceu)
{
    int aprovacao = venceu ? 10 : -10;            // ganhou: +10, perdeu: -10
    Sons.Tocar(venceu ? "Vitoria" : "Derrota");
    Procedimentos.Atualizar(procedimento, aprovacao); // risca na lista
    AprovacaoCliente.Mudar(aprovacao);                // mexe na barra
}
```

O `? :` é um "se" curto: `venceu ? 10 : -10` = "se venceu, 10; senão, -10".

**Por que assim:** sem herança, essas 4 linhas estariam copiadas nos 6 minigames, e qualquer mudança teria que ser feita em 6 lugares.

**Por que +10/-10:** começa em 50, então 6 vitórias = 100 e 6 derrotas = 0. Todo minigame pesa igual.

## Como as opções ficam salvas mesmo fechando o jogo?

```csharp
public static float VolumeMusica
{
    get { return PlayerPrefs.GetFloat("VolumeMusica", 0.7f); }  // 0.7 = valor da primeira vez
    set { PlayerPrefs.SetFloat("VolumeMusica", value); }
}
```

O `PlayerPrefs` é um "caderninho" do Unity que fica salvo no computador. A música lê o valor todo quadro (`som.volume = volumeBase * Opcoes.VolumeMusica;`), então muda na hora que o jogador mexe no slider.

**Por que assim:** aqui é o contrário do progresso: opção tem que **continuar** salva. Um arquivo próprio (JSON) daria mais trabalho para 4 valores.

## Como os sons tocam?

```csharp
public static void Tocar(string nome)
{
    if (fonte == null)                         // primeira vez: cria um tocador
    {
        GameObject obj = new GameObject("Efeitos Sonoros");
        Object.DontDestroyOnLoad(obj);         // não some ao trocar de cena
        fonte = obj.AddComponent<AudioSource>();
    }
    AudioClip som = Resources.Load<AudioClip>("Sons/" + nome);
    if (som != null)
        fonte.PlayOneShot(som, Opcoes.VolumeEfeitos);
}
```

De qualquer script é só escrever `Sons.Tocar("Acerto");`. Os botões usam o `SomBotao`, que faz isso sozinho no clique.

**Por que assim:** a outra forma seria um `AudioSource` em cada objeto, com cada som arrastado no Inspector, em todas as cenas. Com o `Resources.Load`, o som é achado pelo nome do arquivo. E o tocador não some ao trocar de cena, então o som não corta no meio.
