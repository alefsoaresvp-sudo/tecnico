# Memória em Movimento

Jogo educativo 2D para a Semana da Consciência Negra — 3º ano do Ensino Médio.

**Proposta 5: Linha do Tempo Interativa — História e resistência negra.**

## Abrir o jogo

Depois de ativar o GitHub Pages, o jogo ficará disponível em: https://alefsoaresvp-sudo.github.io/tecnico/

## Como publicar uma primeira vez

1. Abra [Configurações do GitHub Pages](https://github.com/alefsoaresvp-sudo/tecnico/settings/pages).
2. Em **Build and deployment**, escolha **GitHub Actions** como Source.
3. Abra [Actions — Publicar jogo no GitHub Pages](https://github.com/alefsoaresvp-sudo/tecnico/actions/workflows/pages.yml) e clique em **Run workflow** na branch `main`.
4. Quando o processo ficar verde/concluído, abra o endereço do jogo acima.

O workflow já está no repositório. Essa seleção inicial nas configurações é necessária porque o GitHub Pages ainda não estava habilitado no repositório.

## Como jogar

1. Inicie a jornada.
2. Em cada capítulo, organize os acontecimentos do mais antigo para o mais recente.
3. Arraste um cartão para uma posição ou toque no cartão e depois no espaço desejado.
4. Confira a sequência para desbloquear os registros históricos.
5. Leia as explicações e avance para o próximo capítulo.

## Conteúdo

São quatro capítulos e onze marcos históricos selecionados entre 1695 e 2023. O jogo traz fontes públicas oficiais e legislação brasileira. A linha do tempo é uma seleção didática, não uma lista exaustiva da história da população negra no Brasil.

## Requisitos

Nenhuma instalação, conta, banco de dados ou biblioteca externa para jogar. O jogo é executado em HTML, CSS e JavaScript no próprio navegador e funciona em computador e celular.

## Privacidade

O progresso é salvo apenas no armazenamento local do navegador (`localStorage`). Nenhum cadastro ou dado pessoal é solicitado.

## Arquivos

- `index.html` — jogo completo.
- `FICHA_DO_JOGO.md` — objetivo, regras, capítulos, tecnologias e fontes para a apresentação escolar.
- `.github/workflows/pages.yml` — publicação automática no GitHub Pages.
