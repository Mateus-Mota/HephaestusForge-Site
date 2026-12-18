---
title: Changelog
description: Histórico de lançamentos e principais melhorias do HephaestusForge.
---

## `v0.8.0` (Dezembro 2026) · Estúdios de Criação, Acervo e Contratos v2

Primeira versão estável da série **v0.8**. Traz o Acervo de assets para o menu principal, um Sintetizador de SFX bem maior, o Skeleton 2D completo com export para Godot 4, um terminal embutido, IA por chave de API na ideação e os novos contratos de dados (mapas de fase, músicas chiptune e tarefas 1.2.0).

### Novidades
- **Acervo de assets no menu principal**: navegue, importe (.zip ou pasta) e reaproveite a sua biblioteca de recursos pela tela inicial e pelo Preview de PoCs. O app guarda a pasta da biblioteca.
- **Skeleton 2D nos modos Setup e Animate**: monte o rig com ossos e imagens nos slots, anime posição, rotação e escala com curvas de easing, pose FK e edição de ossos, e exporte para Godot 4 (um Sprite2D por slot com trilhas de posição e escala).
- **Sintetizador de SFX**: filtros e efeitos, mutar com seed, cadeados por parâmetro, histórico e banco de sons.
- **Contrato de mapa de fase v2**: camadas IntGrid, tiles automáticos por regra e entidades com campos tipados, tipos de entidade por projeto e um modelo puro da fase para pintar, mover e editar.
- **Chiptune com instrumentos e efeitos**: instrumentos reutilizáveis (envelope de volume, arpejo, duty, vibrato), efeitos por passo no motor do tracker e exportação de um WAV por canal.
- **Terminal embutido** no app e **IA por chave de API na ideação**.
- **Kanban**: selo de prioridade, marca Humano e selo Escalado (schema de tarefa 1.2.0), dependências entre cards, busca estruturada com filtros salvos e agentes que pedem o próximo card pelo MCP.
- **Ferramentas de imagem e pixel art**: normal map a partir de um sprite ou em lote, texturas procedurais, pixelização de imagem, leitor de PSD em camadas, .vox do MagicaVoxel no visualizador 3D, tags do Aseprite como animações e paletas .hex / .gpl.
- **Radar de Ferramentas**: 50 ferramentas e skills novas, cada uma com uma ideia para o HephaestusForge.
- **Menu principal vivo**: projetos recentes em cartuchos 3D e uma aura de ambiente que segue as cores do projeto.

### Correções
- O Modo Zen do GDD agora cobre o cabeçalho e mostra "Sair (Esc)".
- Os IDs das tarefas do ForgePong seguem o contrato do Kanban, então os cards do template podem ser movidos e editados.
- Botão "Inicializar repositório Git" no inspetor Git quando o workspace não tem repositório.
- O Acervo mostra o motivo do bloqueio ao importar quando falta o nome (ou o autor, em CC-BY).
- A "Nova encomenda" abre a etapa da bigorna do topo, e as mensagens da interface ficaram mais claras.

### Segurança
- Dependências Rust com falhas conhecidas foram atualizadas (incluindo o SQLite 3.54.1), o HTML do GDD e da impressão passa por um sanitizador único, e o CI do projeto agora audita dependências e procura segredos.

É o `v0.8.0-beta.1` sem mudanças de código: o beta passou no QA (3.868 testes do front, testes e clippy do Rust, schemas e telas principais) e ganhou só o número final.

## `v0.7.1` (Dezembro 2026) · Correções do Hub de Agentes

Patch da série **v0.7**: logs mais fáceis de ler, avisos de ferramenta mais discretos e respostas formatadas no Hub de Agentes, progresso ao descartar uma revisão, fim dos workspaces repetidos e uma busca utilizável no Radar de Ferramentas.

### Correções
- **Hub de Agentes: falha de ferramenta contornada aparece como aviso discreto**: no log, a etapa que falhou mas não derrubou a execução fica em âmbar com o detalhe ao clicar; a caixa vermelha fica reservada para o erro que encerra o run.
- **Hub de Agentes: a resposta final do agente aparece formatada**: negrito, código e listas são renderizados como no Chat, e HTML vindo do agente continua aparecendo como texto.
- **Hub de Agentes: falha de uma ferramenta não vira mais erro do run**: o log separa o comando que falhou do erro que encerra a execução.
- **Revisão do agente: descartar mostra progresso**: depois de confirmar, o botão vira "Descartando…" e as outras ações ficam desativadas até terminar; se falhar, elas voltam e o erro aparece.
- **Configurações: cada projeto aparece uma vez só na lista de workspaces**: caminhos repetidos (barras ou maiúsculas diferentes no Windows) são unificados, mantendo a entrada mais recente.
- **Radar de Ferramentas: o campo de busca tem largura para ler o texto**: os chips de categoria agora rolam na horizontal.

## `v0.7.0` (Dezembro 2026) · Dados com Contrato e Agentes em Paralelo

### Novidades
- **Rodar um card do Kanban com IA e revisar pela tela**: escolha o agente e o papel do card, clique em "Executar com IA" e o agente trabalha num worktree isolado. No fim, a revisão mostra as abas Visual, Diff e Log, com Integrar no projeto, Pedir ajuste e Descartar; "Concluir card" é um passo separado.
- **Hub de Agentes com slots paralelos**: até 2 agentes de IA ao mesmo tempo por padrão (de 1 a 4 nas Configurações), cada um com estado, card, worktree, tempo, saída ao vivo e cancelamento próprio, e o botão "N agentes ativos" na barra de cima.
- **A IA edita os dados dos estúdios sem quebrar o contrato**: novas ferramentas MCP leem e gravam tuning, missões, diálogos e afixos de itens em `.forge/`, conferem o JSON contra o contrato do estúdio antes de gravar e recusam sobrescrever um arquivo que mudou desde a leitura da IA. Os agentes também criam tarefas no Kanban, escrevem documentos e listam os ids do projeto.
- **Kanban com milestones, disciplinas e inspetor lateral**, e **Quebrar GDD em cards**: a IA lê o GDD em modo só leitura e propõe cards; só os que você marcar são criados.
- **A IA sugere kits na Nova encomenda, com o motivo**, e **entrevistas por região** para Áudio, Narrativa e Game Feel & Economia.
- **O Preview lê os dados do projeto pelo contrato**: o runtime HTML5 valida tuning, itens, missões e mapas, e o mapa de fase do Dungeon Generator chega ao Preview e à IA.
- **Radar de Ferramentas**: LDtk, Pixelorama, Laigter, Material Maker, Blockbench, Dust3D, Goxel, Rigby2D, Bfxr, Furnace, vvd.world e Chickxel, cada um com uma ideia para o HephaestusForge.

### Correções
- "Executar com IA" num projeto sem git pede confirmação antes, e o card ganha "Revisar" com "Concluir card" e "Voltar para A fazer".
- Missões, Árvore de Habilidades, Loot Table, Parallax 2D, Behavior Tree, Hitbox & Hurtbox, Dungeon Generator, World Map, Conquistas e Menu de Configurações reabrem o que salvaram; o Chat avisa quando o agente escolhido não está instalado.

---

## `v0.6.0` (Dezembro 2026) · PoC Híbrida: Estúdios ↔ Preview

### Novidades
- **Protótipo jogável a partir dos estúdios**: ao forjar um projeto, o Ritual cria os dados iniciais em `.forge/` e um rascunho jogável em HTML5 que abre direto no Preview.
- **Ajuste ao vivo e playtest assistido no Preview**: tuning aplicado no jogo sem recarregar, IA (Vibe Code) ao lado, e "Relatar bug" ou "Relatar ideia" com print, clipe e log que viram tarefa no Kanban.
- **Nova encomenda mais completa**: entrevista guiada, variações de loop e gancho, direção de arte com imagens de referência e Biblioteca do Ritual com busca e grupos.
- **Central de Agentes de IA** nas Configurações do Menu principal, com detecção, login, MCP e agente padrão; GitHub Copilot CLI, Cline e Freebuff entram no catálogo.
- **Estúdios que lembram o que foi feito**, painéis redimensionáveis em todas as telas e Shader 2D animando sprite sheets.

### Melhorias
- **Ideação com IA só no Claude Code**: a IA da Nova encomenda e o "Gerar com IA" dos estúdios usam o Claude Code, o único agente com modo verificado sem ferramentas e sem MCP; os outros agentes continuam no Chat.
- **Mais segurança na IA**: capturas do Preview só quando o app pede, log do jogo limitado e marcado como não confiável, ideação só em modo verificado sem ferramentas, "Conectar MCP" com confirmação e exportadores sem injeção de código.

### Correções
- Projetos HTML5 aparecem como HTML5 e o Play abre o Preview; texto do Chat selecionável; o tuning salvo não apaga edições; relatos do playtest não se sobrescrevem; e mais de 15 correções nos estúdios, no Preview, na IA e na importação.

---

## `v0.5.0` (Novembro 2026) · VibeCoding First: Chat Principal & IA nos Estúdios

### Novidades
- **Chat com a IA como tela principal e gaveta sincronizada**: o Chat (`Ctrl+J`) passa a ser a tela inicial, compartilhando histórico, agente ativo e chips de contexto com o painel lateral, com layout responsivo em duas colunas widescreen, compositor redimensionável e atalhos diretos para GDD, Kanban, Estúdios e Godot.
- **Gerar com IA nos Estúdios (modo só leitura) + Seletor de Agente**: os assistentes de Diálogo, Missões, Árvore de Habilidades e Lore (Codex/GDD) geram JSON direto na prévia usando o agente selecionado (Claude Code, Antigravity, Gemini, OpenCode ou Codex) e contextualizados no tema do projeto ativo.
- **Pensar o jogo com a IA na Nova encomenda**: painel de ideação, sugestões ✨ por campo, sugestão de pacotes da Biblioteca de Recursos, catálogo completo de centelhas com jogos de referência (Hades, Celeste, Stardew Valley, Hollow Knight) e continuidade direta no Chat do projeto.
- **HUD inicial adaptado ao gênero e Configurações no Menu principal**: gêneros pacíficos (Tycoon, Cozy, Narrativa, Simulador, Puzzle) iniciam com contadores de recursos em vez de barra de HP de combate; acesso direto às Configurações no Menu principal para pasta padrão de projetos e Biblioteca de Recursos.

### Correções
- Alertas amigáveis para ferramentas externas ausentes com botão de download/configuração, normalização Unicode e proteção contra nomes reservados do Windows na Bigorna, leitura de `Tilesheet.txt` no Estúdio de Sprites, rótulos neutros de IA, detecção da versão real do Godot e reconexão MCP automática.

---

## `v0.4.0` (Novembro 2026) · Integração com IA

### Novidades
- **Agentes de IA dentro do app**: Claude Code, Codex, OpenCode, Gemini e Antigravity rodam direto no projeto, com saída ao vivo, conversa contínua, revisão do que mudou e desfazer por arquivo.
- **HephaestusForge como servidor MCP**: os agentes leem GDD, tarefas, assets, estúdios, busca e grafo, e movem tarefas no Kanban.
- **Login dos agentes pelo app** e **painel de IA** com botão próprio na barra de cima e modo tela cheia.
- **Estúdios conectados ao Godot**: "Conectar ao Godot", "Testar no Preview" em HTML5 e ponte entre os estúdios de RPG.
- Painéis laterais redimensionáveis; o app abre maximizado.

### Correções
- Trocar de projeto não mistura mais dados do anterior (Codex, Galeria, Mapa, Grafo e FSM).
- "Voltar" da Nova encomenda, previews HTML5 no app instalado, tour e HUD do Ritual.

---

## `v0.3.0` (Novembro 2026)

### Novidades & UX
- **Barra lateral 100% customizável**: todos os módulos (incluindo GDD, Kanban, Mapa e Estúdios) podem ser fixados, desafixados e reordenados com badges dinâmicos e botão *Restaurar barra padrão*.
- **Arraste manual no Kanban para Windows WebView2**: migração do drag-and-drop para *pointer events* nativos com pré-visualização da coluna alvo.
- **Cena principal jogável ligada aos Starter Packs & Estúdios**: projetos Godot 2D criados no Ritual já nascem com cena jogável e integração direta com os Estúdios 2D.
- **Radar de Ferramentas Públicas**: renomeado em Skills para refletir catálogos de ferramentas públicas e open source.
- **Limpeza do Catálogo de Assets**: remoção dos 14 atalhos duplicados de estúdios internos, centralizando o acesso pelo botão *Abrir Estúdios →*.

### Arquitetura & Qualidade
- **Zero `: any` em produção** (`0 errors, 0 warnings` no linter estático e Design Tokens).
- **Modularização profunda** dos principais workspaces e estúdios (`PromptWorkspace`, `SkillsWorkspace`, `FlowWorkspace`, `SettingsWorkspace`, `AssetDetailModal`, `ProjectForgeWizardModal`, `TaskDetailModal`, `Navigator`, `CameraZoneStudioModal`, `Parallax2dStudioModal`).
- **Expansão de cobertura de testes unitários** no frontend e core Rust.

---

## `v0.2.5`
- Primeira release pública do host desktop Tauri v2 Full-Rust com editor GDD CodeMirror 6, Kanban LexoRank, Grafo de Conhecimento Cytoscape, Catálogo de Assets e Estúdios 2D/3D.
