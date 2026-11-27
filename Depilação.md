# Depilação

Duas etapas, na ordem do procedimento real: **1. espalhar a cera** com a espátula, **2. puxar** as tiras apertando ESPAÇO na hora certa. Puxar na hora errada dói ("Ai!") e tira pontos.

| Espalhando a cera | Puxando | Resultado |
| --- | --- | --- |
| ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Depilacao%201.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Depilacao%202.png) | ![](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Depilacao%203.png) |

## Como os pelos são criados?

Uma grade de pelos, cada um num lugar um pouco sorteado e meio torto:

```csharp
for (int i = 0; i < colunas; i++)
    for (int j = 0; j < linhas; j++)
    {
        float u = (i + 0.5f + Random.Range(-0.4f, 0.4f)) / colunas;   // posição na grade + um sorteio
        float v = (j + 0.5f + Random.Range(-0.4f, 0.4f)) / linhas;
        GameObject cilindro = Formas3D.CriarObj(PrimitiveType.Cylinder, pasta, materialPelo);
        cilindro.transform.rotation = areaPele.rotation * Quaternion.Euler(Random.Range(-25f, 25f), Random.Range(0f, 360f), Random.Range(-25f, 25f));
        // ... guarda o pelo na lista
    }
```

**Por que grade + sorteio:** sorteando a posição inteira, alguns pelos cairiam amontoados e ficariam buracos. A grade garante pelo na pele toda; o sorteio tira a cara de "plantinha em fila".

## Como a cera gruda nos pelos?

Cada pelo tem um **estado**: 0 = sem cera, 1 = com cera, 2 = arrancado. A espátula muda o estado dos pelos perto do mouse:

```csharp
void Aplicar(Vector3 ponto, int de, int para)
{
    foreach (Pelo pelo in pelos)
        if (pelo.estado == de && Vector3.Distance(pelo.posicao, ponto) <= raioFerramenta)
            MudarEstado(pelo, para);   // 1 = fica cor de cera, 2 = some
}
```

A etapa passa quando 90% dos pelos estão com cera. A cera amarela é uma textura transparente por cima da pele, pintada igual à unha da manicure.

Para o mouse "tocar" a pele 3D, o jogo cria um plano invisível na pele e vê onde o raio que sai da câmera pelo mouse bate nele:

```csharp
Plane plano = new Plane(normal, pontoDoPlano);
Ray raio = camera.ScreenPointToRay(Input.mousePosition);   // linha da câmera passando pelo mouse
plano.Raycast(raio, out float distancia);
ponto = raio.GetPoint(distancia);                           // onde a linha encosta na pele
```

## Como funciona o marcador que vai e volta?

```csharp
float PosicaoMarcador()
{
    float velocidade = velocidadeBarra * (1f + aumentoPorTira * tiraAtual);   // mais rápido a cada tira
    return Mathf.PingPong(tempoBarra * velocidade, 1f);
}
```

`PingPong` faz um número ir de 0 até 1 e voltar, sem parar (tempo 0 → 0; 0,5 → 0,5; 1 → 1; 1,5 → 0,5; 2 → 0).

No ESPAÇO:

```csharp
if (Mathf.Abs(posicao - zonaCentro) > zonaLargura / 2f)   // fora da zona verde
{
    pontos = Mathf.Max(0, pontos - pontosPorErro);       // doeu!
    Reagir("Ai!", rostoDor, 1f);
    tremor = 0.25f;                                      // a câmera treme
    return;
}
StartCoroutine(ArrancarTira(tiraAtual));                 // acertou: o pano sai voando
```

A cada tira a zona verde fica menor e muda de lugar.

**Por que assim:** a etapa de puxar é a que mais ensina (puxar na hora errada dói), então é a única que tira pontos. As etapas ficam na mesma cena (um `enum Etapa` com `switch`) porque a pele e os pelos precisam continuar iguais de uma etapa para a outra.
