<div align="center">
  <h1>DELTARUNE — PT-BR</h1>
  <p>Uma tradução não oficial para o português brasileiro do jogo <a href="https://deltarune.com/"><b>DELTARUNE</b></a>, de Toby Fox.<br>
</div>

---

## 🔍 Progresso
O progresso abaixo é atualizado automaticamente a cada alteração no repositório.

|  Capítulo  | Progresso |
| ---------- | :-------: |
| Capítulo 1 |   0.00%   |
| Capítulo 2 |   0.00%   |
| Capítulo 3 |   0.00%   |
| Capítulo 4 |  0.00%   |
| Capítulo 5 |  85.00%   |

> Note que: a parte da tradução e programação é feita SOLO e por pura paixão. Como DELTARUNE possui uma **grande** quantidade de conteúdo, as atualizações podem levar algum tempo, mas mesmo assim buscamos entregar algo com uma qualidade que se assemelhe ao "oficial".

---

## 📝 Sobre a tradução

Para adicionar a língua portuguesa no DELTARUNE, nós seguimos uma abordagem diferente que, em vez de substituir todas as falas do arquivo de linguagem da versão inglesa do jogo para o português, nós fizemos um patch que nos possibilita adicionar um arquivo de linguagem totalmente novo e sem depender dos outros (`lang_pt.json`), isso facilita as coisas e mantém o jogo intacto nos outros idiomas.

Vale lembrar que a versão portuguesa anda junto da japonesa, ou seja, só traduzimos os termos que o japonês TAMBÉM traduz, isso ajuda a entregar uma tradução muito mais fiel a visão do próprio Toby Fox e dá uma experiência mais próxima de algo "oficial", assim, mantendo o jogo inteiramente fiel à própria identidade.

E para deixar claro, todo o conteúdo do jogo é mantido absolutamente intocado e em sua versão original, com o jogador podendo alternar entre os idiomas sem precisar remover/substituir arquivos após adicionar a tradução, basta mudar o idioma como você normalmente faria no menu de seleção de capítulos.

A personalidade de cada personagem foi adaptada para a versão portuguesa, seja o modo de falar, uso de gírias e etc. Sempre que for necessário, certos diálogos, piadas e referências serão adaptadas para soarem mais naturais em português, sem perder a intenção original. 

Também usamos um [Glossário](docs/GLOSSARIO.md) e revisamos continuamente a tradução, corrigindo erros e refinando certas coisas com o passar do tempo, você pode ver mais sobre isso no próximo tópico abaixo.

---

## 📦 Um dos nossos diferenciais

Juntamente da nossa tradução, também criamos um **sistema de atualização automática**, pois sabemos o quão chato é ficar baixando e substituindo arquivos toda vez que atualizam, o único problema é: o DELTARUNE funciona em Sandbox, significando que o jogo não pode acessar nenhuma pasta do seu computador sem ser a pasta dos seus saves ou a própria pasta do executável e subpastas, por isso, desenvolvemos a nossa própria DLL em C++ que nos dá uma "mãozinha", utilizamos uma função de carregar DLLs que a própria engine disponibiliza, fazendo o executável carregá-la e usá-la como intermediadora pra isso.

Sempre que você iniciar o DELTARUNE, essa DLL verifica por novas versões neste repositório do GitHub e, se sua versão estiver desatualizada, um aviso é exibido informando que sua versão portuguesa está desatualizada e permite que você escolha entre baixar a nova versão agora ou depois, caso opte por baixar agora, nosso sistema faz tudo pra você, basta esperar a atualização ser concluída e apertar em reiniciar, a tela de seleção de capítulo será aberta de novo e pronto! Você já está na nova versão.

Se desejar, pode ver esta [preview](https://cdn.discordapp.com/attachments/1504966275418558676/1546281589552582748/2026-09-06_18-59-37.mp4?ex=6b1d1db3&is=6b1bcc33&hm=4a5fa4735ba6db4fe77ba900c1fa09b87a6c02e1852634a1ea5defc2e1952a9a&) de uma das versões iniciais desse sistema (note que este vídeo não mostra a versão mais recente).

---

## ❗ Encontrou um erro na tradução?

A gente sente muito por isso ter te incomodado, de verdade, independente se for um crash, erro de tradução, pronome, bug ou qualquer outra coisa, você pode reportar esse erro abrindo uma [Issue](https://github.com/wvntr/deltarune-ptbr/issues/new) e descrevendo em detalhes o que aconteceu e nós corrigiremos o problema com todo prazer!
Caso não queira fazer isso, está tudo bem! Você pode entrar no nosso [Discord](https://discord.gg/jh4r47Hdnn) e reportar por lá mesmo!

Independente do resultado do seu reporte, nós agradecemos muito pela sua atenção e por dedicar um tempinho para isso! ❤️

> Caso o erro seja relacionado aos **pronomes de Kris**, tenha em mente que o personagem **não tem gênero definido originalmente** e essa característica foi preservada na tradução. Caso encontre uma atribuição de gênero incorreta, nos avise.
---

## 📖 [Glossário](docs/GLOSSARIO.md)

Para manter a tradução consistente do início ao fim, utilizamos um pequeno glossário com os principais termos usados no projeto.

Lá, nós documentamos as traduções de personagens, itens, locais, mecânicas e outras decisões de localização adotadas pela nossa equipe. 
Esse documento é atualizado continuamente conforme o desenvolvimento da tradução avança.

---

## 🤝 Equipe

| Função        | Colaboradores |
| :------------ | :------------ |
| Coordenação   | angelstalliz |
| Tradução      | angelstalliz |
| Voice Acting  | FennyxRush (Cap. 5) |
| Testers       | Batotaskk, KazzyTTV, MattViperAU, UnderStaleHe |

---

## ⚠️ Aviso

DELTARUNE é propriedade de Toby Fox.

Este projeto é independente, sem fins lucrativos e criado exclusivamente para disponibilizar uma localização em português brasileiro para dar experiência mais confortável aos jogadores que preferem jogar em seu idioma nativo.

Nenhum arquivo executável do jogo é distribuído por este repositório.
