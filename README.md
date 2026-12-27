# Mapa 3D interativo de Minecraft

**Visualização espacial em TouchDesigner · Documentação de desenvolvimento**

A proposta é apresentar um mundo de Minecraft como uma experiência tridimensional navegável fora do jogo, com terreno, construções e elementos do mundo renderizados em tempo real. O foco é explorar a paisagem em um monitor ou projeção, mantendo a visualização separada do servidor de jogo.

## Contexto do projeto

Um protótipo baseado em uma cópia do mundo já demonstrou a representação de blocos e construções, exploração por câmera e integração de atualizações selecionadas. A etapa atual é consolidar a arquitetura, a estabilidade e os critérios de teste. Esta publicação descreve somente o planejamento.

## Arquitetura conceitual

```mermaid
flowchart LR
  A[Cópia autorizada do mundo] --> B[Extração de geometria em regiões]
  B --> C[Representação 3D]
  D[Atualizações seletivas somente leitura] --> E[Estado visual local]
  E --> C
  F[Mouse ou gestos] --> G[Câmera virtual]
  G --> C
  C --> H[TouchDesigner / projeção]
```

## Roadmap

- [ ] Documentar a extração de geometria a partir de cópias autorizadas, sem modificar o mundo principal.
- [ ] Organizar regiões carregáveis ao redor da câmera e descarregar áreas distantes para reduzir o custo de renderização.
- [ ] Melhorar materiais, iluminação, escala, controle de câmera e retorno à região inicial.
- [ ] Consolidar a visualização de alterações de blocos por atualizações seletivas.
- [ ] Estudar representações de entidades carregadas, com interpolação de movimento e sem exibir dados pessoais.
- [ ] Testar em mundo de exemplo isolado, incluindo perda de conexão, atualização de blocos e navegação prolongada.

## Critérios de validação

- A visualização não altera o mundo ou a sessão do servidor.
- Áreas distantes podem ser descarregadas sem lacunas persistentes na região explorada.
- Atualizações válidas são representadas sem inventar entidades ou estados inexistentes.
- Perda de conexão é identificada; o estado visual anterior não é divulgado como atualização em tempo real.
- O sistema mantém controles compreensíveis e pode ser testado com uma cópia isolada.

## Limites e segurança

O protótipo depende da compatibilidade entre o formato do mundo, a geração da geometria e a renderização. A disponibilidade de uma região ou entidade não garante sua atualização imediata. Qualquer extração ou sincronização deve respeitar permissões, licenças e privacidade.

Não são publicados mapas brutos, arquivos de mundo, configurações de servidor, texturas de terceiros, identificadores ou registros de jogadores, credenciais, logs, código-fonte ou projetos executáveis. Esta documentação não representa um servidor público nem um download do sistema.
