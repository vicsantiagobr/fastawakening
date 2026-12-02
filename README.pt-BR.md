<p align="center">
  <img src="assets/banner.png" alt="FastAwakening" width="100%">
</p>

<p align="center">
  <b>Automação para RPGs mobile jogados em emuladores Android no PC</b><br>
  App Windows · licenciamento online · atualizações assinadas · mais de 5.700 testes automáticos
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="docs/FEATURES.md">Funcionalidades</a> ·
  <a href="docs/ARCHITECTURE.md">Arquitetura</a> ·
  <a href="docs/SECURITY.md">Segurança</a> ·
  <a href="docs/ENGINEERING.md">Engenharia</a>
</p>

---

> **Sobre este repositório.** O FastAwakening é um produto comercial. O código-fonte é proprietário e fica num
> repositório privado. Este repositório público é uma vitrine: mostra o que o produto faz, como é construído e como
> protege os jogadores e a si mesmo. Não contém código-fonte, mapeamentos do jogo nem detalhes que ajudem alguém a
> copiar ou burlar o produto.
>
> Os documentos em `docs/` estão em inglês.

## O que é

O FastAwakening é um aplicativo para Windows que joga as partes repetitivas de dois RPGs mobile:

- **Saint Seiya Awakening**;
- **Getamon**, no cliente GTarcade.

Os dois jogos rodam num emulador Android no mesmo PC.

O jogador escolhe uma rotina num hub com o visual do jogo, por exemplo:

- capítulos da história;
- diárias;
- Torre do Selo;
- eventos;
- gestão de cosmos.

O bot conduz o emulador até terminar. Ele se recupera sozinho das interrupções comuns: popups, quedas de conexão,
emulador travado e jogo reiniciado. Quando não consegue se recuperar, para com segurança e explica o motivo.

É vendido aos jogadores como produto licenciado, em três edições:

| Edição | Inclui |
|---|---|
| **Completa** | Saint Seiya Awakening + Getamon |
| **Awakening** | Saint Seiya Awakening |
| **Getamon** | Getamon (GTarcade) |

## Destaques

- **Mais de quinze rotinas automáticas** nos dois jogos ([lista completa](docs/FEATURES.md)).
- **Sabe em que tela está.** O bot identifica a tela atual antes de cada ação e confere o resultado depois. Nunca
  repete uma ação de efeito incerto.
- **Regras de segurança no motor.** Nunca compra nada, nunca mexe em itens travados ou equipados e fecha popups pelo
  X.
- **Funciona nos emuladores que os jogadores já usam:** MuMu Player, LDPlayer, BlueStacks e MSI App Player. Vários
  ao mesmo tempo.
- **Atualização com um clique.** O manifesto da atualização é assinado, e o instalador baixado é conferido antes de
  rodar.
- **Diagnóstico pelo próprio jogador.** Quando algo falha, o app gera um relatório com a causa exata, e o jogador
  envia para o suporte com um clique. Dados pessoais e segredos são removidos antes.
- **Avisos no Telegram** quando uma tarefa termina. Usam o bot do próprio jogador, e o token nunca sai do PC dele.
- **Qualidade testada offline.** Mais de 5.700 testes automáticos e gravações de sessões reais reproduzidas sem tocar
  em nenhuma conta.

## Como é construído

- **App desktop.** Python, compilado para código de máquina nativo na distribuição, sem bytecode legível. Cada edição
  tem seu instalador Windows.
- **Motores de automação.** Um por rotina, com uma base comum de reconhecimento de tela, entrada e recuperação.
- **Serviço de licenças.** Backend serverless em TypeScript, com banco SQL, armazenamento de arquivos e um painel
  administrativo que funciona pelo celular.
- **App Android (experimental).** Explora a automação direto no celular.

Detalhes em [ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Como se mantém seguro

- **Licenças assinadas criptograficamente.** O app só aceita licenças assinadas com a chave privada do vendedor, que
  nunca sai das máquinas dele. Cada licença fica vinculada ao PC do jogador.
- **Respostas do servidor também assinadas.** Cada verificação online leva um desafio de uso único. O servidor assina
  a resposta junto com esse desafio, e o app recusa qualquer resposta falsa ou repetida.
- **Integridade que falha fechada.** O app confere os próprios arquivos ao abrir. Uma instalação modificada se recusa
  a rodar.
- **Nenhum segredo no cliente.** O app distribuído tem apenas chaves públicas.
- **Privacidade por padrão.** O diagnóstico fica no PC e só sai quando o jogador clica em *Enviar*, já sem chaves de
  licença, tokens e senhas.
- **Atualizações seguras.** O download é feito só por HTTPS e conferido contra um hash assinado antes de rodar.

Detalhes, modelo de ameaças e limites de cada camada em [SECURITY.md](docs/SECURITY.md).

## Como é desenvolvido

Feito e mantido por um único desenvolvedor, com uso intenso do [Claude Code](https://claude.com/claude-code) como par
de programação. O desenvolvimento segue algumas regras:

- toda correção é reproduzida offline primeiro;
- os testes rodam por módulo;
- o build é validado depois de compilar;
- toda versão é validada antes de chegar aos jogadores.

Veja [ENGINEERING.md](docs/ENGINEERING.md).

## Licença

Documentação e imagens © FastAwakening. Todos os direitos reservados. Veja [LICENSE.md](LICENSE.md).
Saint Seiya Awakening, Getamon e GTarcade são marcas de seus respectivos donos. Este projeto não é afiliado a eles nem
endossado por eles.
