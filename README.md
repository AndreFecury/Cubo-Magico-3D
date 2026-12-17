<div align="center">

<img src="https://raw.githubusercontent.com/AndreFecury/AndreFecury/main/assets/cubo.svg" width="480" alt="Cubo mágico 3D para Android" />

# Cubo Mágico 3D · Android

App de cubo mágico 3x3 com cronômetro, feito no **MIT App Inventor**.

![MIT App Inventor](https://img.shields.io/badge/MIT%20App%20Inventor-blocos-orange?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

## Sobre

Um dos meus primeiros apps Android, feito com programação em blocos no [MIT App Inventor](https://appinventor.mit.edu). O usuário gira as faces do cubo com toques, embaralha o cubo e cronometra quanto tempo leva para resolver.

## O que eu fiz e o que vem de extensões

O cubo 3D vem da extensão **RubiksCube** (`com.aktech.rubikscube`), que desenha o cubo, faz os giros e avisa quando ele está resolvido. Os créditos dessa parte são do autor da extensão.

A minha parte, em blocos:

- **Cronômetro** com Start, Stop e Reset, usando o componente Clock (atualização a cada 10 ms), no formato `hh:mm:ss`.
- **Embaralhar:** gera uma sequência de 25 movimentos aleatórios e aplica no cubo.
- **Reiniciar:** volta o cubo ao estado inicial. O app **não tem um algoritmo que resolve o cubo**.
- **Aviso de cubo resolvido** e a montagem da interface.

O projeto também inclui a extensão **TFormat** (`de.bodymindpower.TFormat`), para formatar durações.

## Como abrir o projeto

1. Baixe [`cubo_magico_andre.aia`](cubo_magico_andre.aia).
2. Entre em [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu).
3. Use **Projects > Import project (.aia) from my computer**.

## Como instalar o app

O APK está nas [Releases](../../releases/latest). No celular, permita a instalação de apps de fontes desconhecidas se o sistema pedir.

## Tecnologias

| | |
|---|---|
| Ferramenta | MIT App Inventor (programação em blocos) |
| Plataforma | Android |
| Extensões | RubiksCube (`com.aktech.rubikscube`), TFormat (`de.bodymindpower.TFormat`) |

---

<div align="center"><sub>Feito por <a href="https://github.com/AndreFecury">André Fecury</a> · Manaus, AM</sub></div>
