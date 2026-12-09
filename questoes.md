# Questões de interpretação e reflexão

**Aluno:** Luiz Henrique Bernardo Gomes

## Questão 1

*Por que salvar site_final2.html, site_final3.html... não é um controle de versões eficiente? Cite três vantagens do Git.*

Esse método cria várias cópias soltas e confusas: não dá para saber **o que mudou** de uma para outra, **quem** mudou, **quando** e **por quê**. Também é difícil voltar a uma versão que funcionava, ocupa espaço à toa e, em equipe, um acaba sobrescrevendo o trabalho do outro.

**Três vantagens do Git:**

1. **Histórico completo:** cada commit guarda autor, data e mensagem, então é possível rastrear qualquer alteração e até a origem de um erro.

2. **Recuperação de versões:** dá para voltar a um momento em que o projeto funcionava, sem depender de cópias manuais.

3. **Colaboração segura:** com branches, várias pessoas trabalham ao mesmo tempo sem apagar o trabalho dos outros; o repositório ainda serve de cópia de segurança.

## Questão 2

*Qual a diferença entre Git e GitHub? É possível usar Git sem GitHub? Justifique.*

**Git** é o programa de controle de versões. Ele é gratuito e funciona no computador, mesmo sem internet. **GitHub** é a plataforma online que hospeda repositórios Git e permite compartilhar, colaborar, revisar código em Pull Requests e publicar sites (GitHub Pages).

**Sim, é possível usar Git sem GitHub.** Basta criar um repositório local (git init) e fazer commits no próprio computador; o histórico fica salvo ali. O GitHub só é necessário quando se quer guardar o projeto online ou trabalhar com outras pessoas. Analogia: o Git é o programa que guarda as versões; o GitHub é a nuvem onde elas ficam disponíveis para todos.

## Questão 3

*Reescreva as mensagens de commit "update" e "mudanças" imaginando alterações do seu projeto, e explique a função da staging area com uma analogia sua.*

**"update" →** "Altera a cor de fundo do cabeçalho para azul-escuro"

**"mudanças" →** "Corrige o alinhamento dos cards na seção de áreas"

Mensagens boas começam com um verbo no presente e dizem exatamente o que foi feito.

**Staging area:** é a área onde escolho o que entra no próximo commit. **Analogia:** é como o carrinho de compras do mercado. Eu vou colocando os itens no carrinho (git add), posso tirar ou trocar o que quiser e, só quando passo no caixa (git commit), a compra é registrada. Assim, cada commit leva apenas o que faz sentido ficar junto.

## Questão 4

*Duas pessoas alteraram a mesma linha do style.css em branches diferentes. O que acontece no merge e como resolver?*

Ocorre um **conflito de merge**: o Git não sabe qual das duas versões é a correta, então interrompe a integração e marca o trecho no arquivo:

    <<<<<<< HEAD
    header { background-color: #1E3A8A; }
    =======
    header { background-color: #0F766E; }
    >>>>>>> nova-cor

**Como resolver:** 1) abrir o arquivo e decidir o que manter (uma das versões, a outra ou uma combinação); 2) apagar os marcadores <<<<<<<, ======= e >>>>>>>; 3) salvar, usar git add no arquivo e fazer um novo commit para concluir o merge. No GitHub, também dá para usar o botão "Resolve conflicts" no Pull Request.

## Questão 5

*Alguém fez commit de uma senha em um repositório público e depois apagou o arquivo. O problema foi resolvido? O que deveria fazer?*

**Não, o problema não foi resolvido.** O Git guarda todo o histórico: mesmo apagado, o arquivo continua nos commits antigos e qualquer pessoa pode vê-lo. Em repositórios públicos, robôs podem copiar a senha em poucos minutos.

**O que fazer:** 1) **trocar a senha imediatamente** (e revogar chaves ou tokens, se houver); 2) remover o dado do histórico com ferramentas como git filter-repo ou BFG, ou recriar o repositório; 3) avisar os responsáveis; 4) evitar que se repita, usando .gitignore e variáveis de ambiente em vez de escrever senhas no código.

## Questão 6

*Como uma equipe profissional usaria branches, Pull Requests e revisão de código para lançar uma funcionalidade sem prejudicar os usuários?*

A equipe mantém a **main** sempre estável e desenvolve a novidade em uma **branch própria**. O fluxo é:

1. Criar uma branch a partir da main (por exemplo, nova-funcionalidade) e fazer commits pequenos e claros.

2. Enviar a branch ao GitHub e abrir um **Pull Request**.

3. Os colegas fazem a **revisão de código**: comentam, sugerem melhorias e apontam erros.

4. Testes automáticos (CI/CD) rodam a cada commit para garantir que nada quebrou.

5. Com a aprovação e os testes passando, é feito o **merge** na main e a funcionalidade é publicada.

Assim os erros são descobertos antes de chegar aos usuários, a main nunca fica quebrada e, se algo der errado depois, é possível reverter o commit.

