# Arquitetura e diagrama de classes

Os 6 minigames herdam de `MinigameBase` e, quando terminam, escrevem o resultado nas classes `static` (`Procedimentos` e `AprovacaoCliente`). A clínica lê essas classes para riscar a lista, mexer na barra e fazer a Lana comentar. A manicure e a micropigmentação pintam numa tela que herda de `TelaDePintura`. Abaixo está uma imagem que entrega um panorama geral das mecânicas implementadas no jogo.

![Diagrama de classes](https://github.com/brawlstarssaitan-cloud/pomo-de-eris/raw/main/Prints/Diagrama%20de%20classes.png)

E, abaixo, está o diagrama de classes, que aborda a maior parte das classes presentes no jogo.

<img width="800" height="400" alt="DiagramaClasseMobile" src="https://github.com/user-attachments/assets/4c3cb152-0995-4537-868f-824674d41ca7" />


## As duas ideias que organizam o código

**1. Herança: o que é igual fica escrito uma vez só.** Todo minigame precisa mostrar o mouse, escrever o tempo, terminar (riscar na lista, mudar a aprovação, tocar o som) e ter um botão SAIR. Isso fica na `MinigameBase`; cada minigame só escreve as regras dele.

**2. Classes `static`: o que precisa sobreviver à troca de cena.** Quando o Unity troca de cena, tudo que estava nela é apagado. O progresso (`Procedimentos`), a aprovação (`AprovacaoCliente`) e as opções (`Opcoes`) ficam em classes `static`, que não pertencem a nenhuma cena.

## Pastas

| Pasta | O que tem |
| --- | --- |
| `Scripts/Comum` | peças do jogo todo: `MinigameBase`, `Procedimentos`, `AprovacaoCliente`, `Opcoes`, `Sons`, `TelaIntroducao`, `TelaDePintura`... |
| `Scripts/Clinica` | `Jogador`, `MouseLook`, `AnimacaoRobo`, `ZonaMinigame`, `ListaItens`, `BarraAprovacao`, `ClienteLana`, `MenuPausa`, `TelaFinal` |
| `Scripts/Menu` | `MenuInicial`, `MenuFundoClinica`, `CameraPasseio` |
| `Scripts/Minigames` | um script (ou pasta) por minigame |
| `Resources/Sons` | os efeitos sonoros, carregados pelo nome |

Ficaram no projeto 3 scripts que o jogo não usa: `CorteCabeloMinigame` (minigame retirado), `ControladorAudio` e `ControladorSensibilidadeMouse`.
