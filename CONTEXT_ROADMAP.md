# AbsentMotion — CONTEXT + ROADMAP

> Documento único de contexto e acompanhamento. Atualizar este arquivo a cada implementação; não criar arquivos de roadmap paralelos.

## Projeto-base

- Repositório derivado: https://github.com/mateusrprj-prog/AbsentMotion
- Projeto upstream: https://github.com/Comett1225/AbsentMotion
- Branch de trabalho: `feature/mesh-warp-liquify`
- Base: branch `main` do fork, sincronizada com o upstream no momento da criação.
- Licença do projeto-base: GPL-3.0. Distribuições derivadas devem cumprir a licença e disponibilizar o código-fonte correspondente.
- Objetivo do usuário: desenvolver no Android usando POCO X7 Pro + GitHub Actions; não depender de PC local.

## Objetivo principal

Adicionar dois efeitos profissionais à área de efeitos do editor, com comportamento inspirado no After Effects:

1. **Mesh Warp** — grade retangular editável, pontos/vertices arrastáveis, deformação suave, densidade configurável, pré-visualização e parâmetros/keyframes persistidos no projeto.
2. **Liquify** — ferramentas de pincel para empurrar, expandir, contrair, girar, suavizar e reconstruir; tamanho, pressão/intensidade, desfazer/refazer e persistência das deformações.

Não adicionar apenas entradas de catálogo ou botões sem renderização real. Um efeito só pode ser marcado como implementado quando estiver ligado ao motor de renderização e passar por testes.

## Arquitetura confirmada na árvore do repositório

- Catálogo de efeitos: `shared/assets/effects/*.json`.
- Motor de efeitos Skia/C++: `shared/cpp/effects.cpp` e `shared/cpp/effects.h`.
- Rotinas de deformação existentes: `shared/cpp/warp.cpp` e `shared/cpp/warp.h`.
- Modelo de efeitos: `shared/kotlin/app/absentmotion/model/Effects.kt`.
- Catálogo Kotlin: `shared/kotlin/app/absentmotion/effects/EffectCatalog.kt`.
- Painel da área de efeitos: `shared/kotlin/app/absentmotion/ui/editor/panels/EffectsPanel.kt`.
- Controles dos parâmetros: `shared/kotlin/app/absentmotion/ui/editor/panels/EffectSettings.kt`.
- Efeito Puppet existente: `shared/assets/effects/puppet.json`, ID nativo `absent.puppet`.
- Testes relevantes: `android/src/test/kotlin/app/absentmotion/effects/PathAndPuppetTest.kt`.
- O efeito Puppet já é uma deformação baseada em pins; pode servir de referência/infraestrutura para Mesh Warp, mas não substitui a grade retangular pedida.
- Há também o efeito `displacementmap`, que é baseado em mapa de deslocamento e não equivale ao Liquify interativo.

## Build Android confirmado

Workflow: `.github/workflows/build.yml`.

- Tem `workflow_dispatch`, `push` de tags `v*` e `pull_request`.
- Compila APKs FOSS e compat em jobs separados.
- Instala JDK 21, Android SDK/NDK e CMake.
- Compila Skia com `tools/build_skia.sh` e biblioteca Xvid do FFamp.
- Usa `./gradlew :app:assembleFossRelease` no job FOSS.
- Faz upload de artefato chamado `foss-apk`; job compat também gera artefato próprio (confirmar nome no restante do workflow antes de referenciar).
- O build é pesado e pode levar até 170 minutos por job.
- Não afirmar que existe APK pronto até uma execução do workflow terminar com sucesso e o artefato ser obtido.

## Roadmap

### Fase 0 — Preparação (em andamento)
- [x] Fork público criado pelo usuário.
- [x] Confirmar permissão de leitura e escrita no fork pela integração GitHub.
- [x] Criar branch isolada `feature/mesh-warp-liquify`.
- [x] Inspecionar a arquitetura e o workflow de build.
- [ ] Confirmar assinatura/identidade do pacote e procedimento de instalação lado a lado com a versão original.
- [ ] Executar build base sem alterações para validar o ambiente do GitHub Actions. O usuário confirmou que habilitou Actions; foi enviado um commit de sincronização na branch para provocar novo evento do PR e iniciar o workflow.

### Fase 1 — Mesh Warp
- [ ] Definir modelo persistente de grade (linhas, colunas, coordenadas de repouso e deslocadas).
- [ ] Implementar interpolação/deformação no motor Skia/C++ com proteção contra inversão/colapso de células.
- [ ] Criar interface de edição de grade sobre a prévia; arrastar vértices com gestos de toque.
- [ ] Adicionar parâmetros de grade, qualidade e bordas.
- [ ] Integrar animação/keyframes se o modelo de dados atual suportar os vértices sem hacks.
- [ ] Testes unitários de mapeamento, limites e persistência; testes de UI de arraste.

### Fase 2 — Liquify
- [ ] Criar mapa de deslocamento acumulativo com coordenadas estáveis.
- [ ] Implementar pincéis Push, Expand, Contract, Twirl, Smooth e Reconstruct.
- [ ] Controles de tamanho, intensidade/pressão e taxa; interpolação de traços para não deixar falhas ao mover o dedo.
- [ ] Histórico de pinceladas com undo/redo e reset.
- [ ] Persistir os traços/mapa no projeto e renderizar no preview/export.
- [ ] Testes de determinismo, bordas, memória e desempenho em imagem/vídeo.

### Fase 3 — Integração e validação
- [x] Registrar Mesh Warp e Liquify no catálogo Distort com shaders SkSL funcionais (primeira versão parametrizada).
- [ ] Substituir os quatro controles numéricos do Mesh Warp por grade visual 3×3 arrastável na prévia.
- [ ] Evoluir Liquify de um único carimbo radial para pintura com múltiplos traços, pressão, interpolação e histórico.
- [ ] Validar salvamento/reabertura de projeto.
- [ ] Validar preview e exportação em imagens e vídeos.
- [ ] Medir desempenho e memória no POCO X7 Pro.
- [ ] Corrigir regressões e documentar limitações reais.

### Fase 4 — APK
- [ ] Disparar workflow manual ou por commit/tag conforme permissões disponíveis.
- [ ] Aguardar os jobs FOSS/compat.
- [ ] Baixar o artefato gerado, conferir que é APK e registrar checksum/tamanho.
- [ ] Entregar o APK com instruções de instalação; não chamar build não testado de concluído.

## Registro de alterações

### 2026-12-02
- Criada a branch `feature/mesh-warp-liquify`.
- Confirmado acesso de escrita ao repositório do usuário.
- Confirmados os pontos de extensão do catálogo, renderer C++/Skia, UI Kotlin e testes.
- Adicionados `meshwarp.json` e `liquify.json` com renderização SkSL, parâmetros animáveis e listagem no catálogo Distort.
- Mesh Warp inicial: quatro pontos internos de uma malha 3×3, com intensidade; ainda sem overlay/drag direto da malha na prévia.
- Liquify inicial: carimbo radial parametrizado com Push, Expand, Contract e Twirl; ainda sem pintura multi-traço, pressão real ou undo/redo por pincelada.
- Traduções pt-BR dos dois efeitos adicionadas.
- PR #1 aberto e marcado como pronto para revisão: https://github.com/mateusrprj-prog/AbsentMotion/pull/1.
- Usuário confirmou a ativação do GitHub Actions em 2026-12-03; commit posterior no roadmap provoca um novo evento `synchronize` para tentar iniciar o workflow.
- No momento da última consulta, ainda não havia execução de CI nem artefato APK.
- APK ainda não compilado nem validado; build exige workflow GitHub Actions com SDK/NDK/Skia.
