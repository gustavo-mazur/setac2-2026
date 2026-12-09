<div align="center">

<img src="public/marca/setac2-logo.png" alt="Logo da Setac²: uma árvore de circuitos dourada dentro de uma nuvem, sobre fundo preto" width="260">

# Setac² 2026

**O site de uma semana acadêmica de Computação, feito como um desktop do Windows 98.**<br>
XIII Semana Tecnológica Acadêmica de Ciência da Computação, UTFPR Santa Helena, 05 e 06 de outubro de 2026

[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)](package.json)
[![React 19](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)](package.json)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](tsconfig.json)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-008080)](LICENSE)

[**Ver o site no ar**](https://setac2-2026.vercel.app) · [Rodar localmente](#rodando) · [Arquitetura](#como-o-código-está-organizado) · [Editar o conteúdo](#editando-o-conteúdo)

</div>

---

## Contexto

- **O problema:** uma semana acadêmica precisa mostrar programação, palestras, minicursos e palestrantes, e levar cada aluno à inscrição da atividade certa, em um site que o público abra no celular e que as pessoas queiram compartilhar.
- **A solução:** um site estático em Next.js cuja identidade é um **desktop do Windows 98 com cara de internet de 1998**: fundo verde-azulado, janelas cinza em relevo, ícones de pixel, barra de tarefas, menu Iniciar e o marquee. No PC, cada página abre como janela; no celular, vira páginas empilhadas.
- **O resultado:** site publicado em [setac2-2026.vercel.app](https://setac2-2026.vercel.app), com página própria e inscrição para cada palestra e minicurso, programação com selo AGORA durante o evento, e a base de código verificada por lint, checagem de tipos, build e testes (veja [Testes](#testes)).

Projeto de faculdade, feito na UTFPR Santa Helena para a Setac², a semana acadêmica do curso de Ciência da Computação. O desenvolvimento foi conduzido por Gustavo Romagnoli Mazur, então presidente do Centro Acadêmico e organizador do evento.

## O que tem

- **Um "sistema operacional" no PC.** Na tela inicial, ícones, menu Iniciar e links abrem janelas pop-up que arrastam, minimizam, maximizam e fecham, cada uma com seu botão na barra de tarefas. Tudo cabe em uma tela, sem rolagem.
- **Páginas normais no celular.** No toque o site vira páginas empilhadas, com alvos de 44px e o menu Iniciar como navegação.
- **Hero em prompt de comando.** A logo em ASCII, as informações do evento no estilo neofetch e uma contagem regressiva no prompt.
- **Monitor CRT.** Textura RGB, linhas de varredura e bordas levemente escurecidas, inclusive na abertura do Windows. O efeito é estático e pode ser desligado no menu Iniciar.
- **Protetor de tela.** Estrelas e logos da Setac² aparecem depois de um minuto sem interação no PC.
- **Programação ao vivo.** Abas por dia; durante o evento, a atividade em andamento ganha o selo AGORA.
- **Inscrição por atividade.** Cada palestra e minicurso tem seu link do Google Forms, configurado em um arquivo só.
- **Tudo estático.** As páginas são geradas no build, com metadata e imagem de compartilhamento próprias, e cada palestra e minicurso tem sua URL (`/palestras/erasmus`, `/minicursos/aws`, `/minicursos/minicurso-2`...).
- **BonziBuddy** como easter egg, a **Lixeira** no desktop com os arquivos que todo aluno de Computação já apagou (não tente esvaziar) e um **404 em tela azul**, claro.

### Acessibilidade

Navegação por teclado com foco visível, controles por toque, e respeito à preferência de **movimento reduzido** (abertura, montagem do desktop, protetor de tela e Bonzi). O Bonzi é ativado por clique, pode ser pausado e dispensado, e não captura a navegação da página. Não há áudio automático. Sem JavaScript, a página abre normalmente.

## Arquitetura

```mermaid
flowchart LR
    D["src/data/<br/>programação, palestras,<br/>palestrantes, inscrições<br/>(TypeScript tipado)"] --> L["src/lib/<br/>helpers, datas, metadata"]
    L --> R["src/app/ (App Router)<br/>páginas geradas no build<br/>generateStaticParams"]
    R --> M{"useOsMode:<br/>PC ou celular?"}
    M -->|PC| OS["components/os/<br/>OsProvider + janelas<br/>arrastar, minimizar, taskbar"]
    M -->|celular| P["Páginas empilhadas<br/>menu Iniciar como navegação"]
    OS --> W["components/win98/<br/>Window, Button, StartMenu..."]
    P --> W
    W --> F["Fx: boot, CRT,<br/>protetor de tela, Bonzi"]
    D -->|link do Google Forms| I["InscricaoButton<br/>abre em nova aba"]
```

No PC, `src/components/os/apps.tsx` diz qual rota vira qual janela (e com que largura) e `OsProvider.tsx` cuida de abrir, focar, arrastar e minimizar. No celular o mesmo link só navega para a página.

### Decisões técnicas e trade-offs

| Decisão | Escolha | Custo ou limite |
| --- | --- | --- |
| Renderização | Páginas estáticas (SSG): `generateStaticParams` e `dynamicParams = false` nas rotas de palestras, minicursos e lixeira | Atualizar conteúdo exige novo build e deploy |
| Conteúdo | Dados em arquivos TypeScript tipados (`src/data/`); o compilador avisa quando falta o slot de uma atividade nova | Quem edita precisa de acesso ao código, sem painel administrativo |
| Inscrição | Link para Google Forms por atividade, aceitando só `https://` | Os dados de inscrição ficam fora do site e não há backend a manter |
| Estilo | Design system próprio (`w98-*`, `web-*`, `sch-*`...), sem Tailwind nem CSS-in-JS | Mais CSS à mão, mas fidelidade ao visual Windows 98 |
| Interface | Janelas no PC, páginas no toque | Duas formas de navegar o mesmo conteúdo para manter |
| Animação | Anime.js na montagem do desktop, com passos discretos inspirados no Windows 98 | Efeito pulado por **Pular**, **Esc**, interação ou movimento reduzido |
| Preferências | `localStorage` para o CRT e `sessionStorage` para o boot | Sem armazenamento, o CRT volta ao padrão e o boot pode repetir |

## Rodando

Precisa do Node 20.9 ou mais novo.

```bash
git clone https://github.com/gustavo-mazur/setac2-2026.git
cd setac2-2026
npm install
npm run dev
```

Abra http://localhost:3000. Não há variáveis de ambiente obrigatórias.

| Script               | O que faz                                                                |
| -------------------- | ------------------------------------------------------------------------ |
| `npm run dev`        | Servidor de desenvolvimento                                              |
| `npm run build`      | Build de produção (todas as páginas estáticas)                           |
| `npm run start`      | Sobe o build de produção                                                 |
| `npm run lint`       | ESLint (`lint:fix` corrige o que der)                                    |
| `npm run format`     | Prettier em tudo (`format:check` só confere)                             |
| `npm run typecheck`  | Gera os tipos das rotas (`next typegen`) e roda `tsc`                    |
| `npm run test:bonzi` | Testes unitários do comportamento do BonziBuddy                          |
| `npm run test:e2e`   | Testes de navegador e capturas do Bonzi e do CRT; exige build atualizado |

## Editando o conteúdo

### Links de inscrição

Tudo em **`src/data/inscricoes.ts`**. Edite os links dos formulários; use `undefined` quando a inscrição ainda não estiver disponível:

```ts
export const INSCRICOES: Record<PalestraId, string | undefined> = {
  'direito-digital': 'https://forms.gle/XXXXXXXX',
  aws: 'https://forms.gle/YYYYYYYY',
  // ...
};
```

Com link, o card mostra **Inscrever-se** (abre em nova aba); sem link, mostra **Inscrições em breve**. Só links `https://` valem. A marca `aDefinir: true` exibe o selo "A DEFINIR", mas não impede a inscrição quando há um link válido.

Palestras e minicursos usam `INSCRICOES`; a competição e o corujão de jogos usam `INSCRICOES_ATIVIDADES`, no mesmo arquivo.

### Dados do evento

Programação, palestras e palestrantes ficam em `src/data/`, e o site inteiro acompanha:

| Arquivo           | O que tem                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| `programacao.ts`  | Programação por dia e `INICIO_EVENTO` (alvo da contagem regressiva)                               |
| `palestras.ts`    | Palestras e minicursos: título, resumo, data, horário, local, palestrantes                        |
| `palestrantes.ts` | Nome, mini bio, LinkedIn opcional e caminho da foto em `public/palestrantes/`; sem foto, iniciais |
| `types.ts`        | Tipos e a lista `PALESTRA_IDS`                                                                    |
| `logo-ascii.ts`   | A logo em ASCII do prompt da hero                                                                 |
| `lixeira.ts`      | Os arquivos zoados da Lixeira (cada um abre no Bloco de Notas)                                    |

**Atividade nova:** adicione o id em `PALESTRA_IDS`, a entrada em `palestras.ts` e o slot em `inscricoes.ts` (o TypeScript avisa se faltar algum). A página dela é criada sozinha no build.

O minicurso **LLMs e agentes de IA na prática**, de Gustavo Mazur e Jorge Camargo, usa o id `minicurso-2` e a rota `/minicursos/minicurso-2`. Seus dados seguem o mesmo fluxo dos demais minicursos. As fotos podem ser JPG ou PNG; prefira retratos 4:5 e informe o caminho em `foto`.

Nome do evento, URL pública e itens de navegação ficam em `src/lib/site.ts`.

## Como o código está organizado

```
src/
  app/            rotas (App Router): /, /programacao, /palestras, /minicursos, /palestrantes, /lixeira, 404
  components/
    boot/         abertura Windows 98 e montagem do desktop
    bonzi/        personagem, falas, sprites e regras de movimento
    crt/          preferência do monitor e controle no menu Iniciar
    motion/       animações das janelas e protetor de tela
    os/           o "sistema": janelas pop-up, barra de tarefas, qual link abre qual janela
    win98/        Window, Button, Taskbar, StartMenu, Tabs, ListView, Terminal...
    event/        Hero (CMD), Schedule, TalkCard, SpeakersWizard, InscricaoButton...
    web90s/       Marquee e enfeites da web antiga
  data/           dados do evento e links de inscrição
  hooks/          relógio, contagem regressiva, arrastar, modo PC/celular
  lib/            datas, helpers de dados, metadata, navegação
  styles/         design system, layout, boot, animações, Bonzi e filtro CRT
public/           ícones em pixel art, logos, sprites e fotos dos palestrantes
tests/            testes Playwright de comportamento e capturas visuais
docs/             pesquisas, especificações e planos de implementação
```

O visual vem do design system da Setac² (classes `w98-*`, `web-*`, `sch-*`, `talk-*`, `spk-*` em `src/styles/bundle.css`), sem Tailwind nem CSS-in-JS. As fontes Pixelify Sans e VT323 são carregadas pelo `next/font`.

## Abertura Windows 98

Boot decorativo de 4,8 segundos: POST, passagem DOS, logo Windows 98 e entrada no desktop. Aparece uma vez por sessão da aba, com **Pular abertura** e **Esc**; pular também registra a sessão. Com movimento reduzido, o conteúdo abre diretamente. Não há áudio automático.

Depois do boot completo, o desktop se monta em aproximadamente 1,1 segundo com Anime.js: barra de tarefas, ícones, contornos dos títulos e pintura das janelas. A sequência usa passos discretos inspirados no Windows 98. Só ocorre após o término automático do splash; **Pular** e **Esc** abrem tudo pronto. Qualquer interação durante a montagem termina o efeito, assim como redimensionar a tela ou ativar movimento reduzido. Recarregar a mesma sessão não repete. O efeito fica isolado em `src/components/boot/revealDesktop.ts`, sem alterar a posição ou o arraste das janelas. [Referências da animação](docs/research/windows-98-desktop-animation.md).

A sequência fica em `src/components/boot/BootScreen.tsx`, o estilo em `src/styles/boot.css` e a logo local em `public/boot/` (origem registrada no README dessa pasta). A logo Windows é uma exceção ao design system solicitada pelo responsável pelo projeto.

Para rever na mesma aba, execute `sessionStorage.removeItem('setac2:boot-seen')` no console do navegador e recarregue. Sem armazenamento disponível, o boot continua pulável, mas pode repetir após recargas. Se a hidratação falhar, a proteção de carregamento libera o conteúdo em até 8 segundos.

Pesquisa e decisões: [inicialização Windows 98](docs/research/windows-98-boot.md).

## Monitor CRT

O efeito começa ligado. Abra **Iniciar > Monitor CRT** para alternar entre ligado e desligado, sem fechar o menu. A preferência fica em `localStorage['setac2:crt']`, acompanha outras abas e é aplicada antes da primeira pintura. Se o navegador bloquear o armazenamento, o controle continua funcionando na aba, mas recarregar volta ao padrão ligado.

As linhas e a máscara RGB são estáticas, sem flashes, chiado ou separação forte das cores. O terminal preserva o preto e a camada não intercepta cliques nem muda o arraste das janelas. No celular e em dispositivos de toque, a textura é mais leve. Impressão e modo de cores forçadas ocultam o efeito; movimento reduzido mantém a textura estática.

O estilo fica em `src/styles/crt.css`, com o controle e o bootstrap em `src/components/crt/`. A abertura tem uma camada própria dentro do diálogo, pois ela fica acima do restante da página.

Pesquisa e decisões: [design do monitor CRT](docs/superpowers/specs/2026-10-01-crt-monitor-design.md). Plano e verificação: [implementação do CRT](docs/superpowers/plans/2026-10-01-crt-monitor.md).

## Protetor de tela

No PC, após 60 segundos sem interação, estrelas e logos em pixel art da Setac² cruzam a tela. Movimento do mouse, clique, tecla ou rolagem fecha o protetor; o clique usado para sair não aciona o conteúdo por trás. Ele não aparece em telas menores que 641px, com ponteiro de toque ou com movimento reduzido.

O comportamento fica em `src/components/motion/Screensaver.tsx`, com estilo em `src/styles/motion.css`.

## BonziBuddy

Clique em **BonziBuddy.exe**, ao lado do terminal, para chamar o gorila roxo. Ele chega surfando, passeia pela tela e conta piadas de computação em português, sem som. Clique nele para conversar; **Pausar** suspende a atividade automática e **Tchau, Bonzi** o dispensa. Só existe uma instância por vez e ele não reaparece automaticamente depois de recarregar ou sair da home.

O personagem e a sprite sheet carregam ao ativar o atalho. Movimento reduzido mantém a pose estática e falas por clique. Controles funcionam com teclado e toque; a animação para enquanto a aba está oculta. A arte usa os sprites históricos, com origem e situação da licença em [public/bonzi/README.md](public/bonzi/README.md).

Pesquisa: [BonziBuddy](docs/research/2026-09-29-bonzibuddy-research.md). Plano e verificação: [implementação](docs/superpowers/plans/2026-09-29-bonzibuddy.md).

## Testes

Os testes verificam ativação e movimento do Bonzi, navegação, preferência do CRT, teclado, toque, armazenamento bloqueado e geometria das janelas. Rode o build antes dos testes de navegador:

```sh
npm run lint
npm run typecheck
npm run test:bonzi
npm run build
npm run test:e2e
```

Os testes unitários usam o suporte nativo a TypeScript do Node 22.18+ (o site mantém seu requisito de Node 20.9+). Os testes de navegador usam Chrome instalado e sobem um servidor de produção na porta 3178, que deve estar livre. Capturas de desktop e celular ficam em `test-results/` após os testes e não entram no Git.

Para gerar apenas as comparações do CRT:

```sh
npm run build
npm run test:e2e -- tests/crt-visual.spec.ts
```

Abra `test-results/crt/visual/index.html` no navegador. O relatório compara efeito desligado, efeito do site e uma variante forte usada somente nos testes, com recortes ampliados de texto. Inclui home, menu e programação em 1440×900, 1920×1080, 390×844 e 320×568, nas densidades de pixels 1× e 2×, além da abertura do Windows. São capturas para inspeção, não baselines automáticas de regressão visual.

## Limitações conhecidas

- Não há CI no repositório: lint, tipos e testes rodam só localmente.
- Os testes de navegador dependem de Chrome instalado e da porta 3178 livre.
- As capturas visuais do CRT servem para inspeção humana, não detectam regressão sozinhas.
- O conteúdo é editado no código; não existe painel administrativo.
- Os sprites do BonziBuddy e a logo do Windows 98 não estão cobertos pela licença MIT (veja [Licença](#licença)).

## Deploy

Feito para a [Vercel](https://vercel.com): importe o repositório e pronto, sem configuração extra. O site está publicado em [setac2-2026.vercel.app](https://setac2-2026.vercel.app). Com domínio próprio, defina `NEXT_PUBLIC_SITE_URL` (ex.: `https://setac.exemplo.com`) para os links de compartilhamento saírem certos.

## Equipe e créditos

- **Gustavo Romagnoli Mazur** ([gustavo-mazur](https://github.com/gustavo-mazur)): presidente do Centro Acadêmico de Ciência da Computação e organizador da Setac² 2026; responsável pelo projeto e pelo código do site.
- Palestrantes e programação: veja `src/data/palestrantes.ts` e `src/data/programacao.ts`.

## Contribuindo

Achou um bug ou quer ajudar? Abra uma issue ou um pull request. Antes de mandar, rode `npm run lint`, `npm run typecheck` e `npm run format`.

## Licença

O código está sob a licença [MIT](LICENSE). A logo e o nome Setac², as fotos dos palestrantes e as informações do evento pertencem aos seus donos e não entram nessa licença.

Os ícones do site são pixel art original, com exceção do BonziBuddy, derivado dos sprites históricos da Bonzi Software. Esses sprites não estão cobertos pela licença MIT do código; sua procedência está em [public/bonzi/README.md](public/bonzi/README.md). A abertura usa a logo Windows 98, atribuída à Microsoft, por solicitação do responsável pelo projeto; a origem está em [public/boot/README.md](public/boot/README.md). Essa marca não faz parte da licença MIT do código.
