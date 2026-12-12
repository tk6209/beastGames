# Estudo: dar vida às capivaras e aos bosses

> Status: levantamento do código existente. O vídeo de referência (`video.mp4`) **não chegou ao
> container** (upload ausente após o restart da sessão); as lições abaixo vêm do código e das
> práticas "Pokémon-like" (idle vivo, anticipation/overshoot, hit-flash, ataque telegrafado).
> Reenviar o vídeo para cruzar com este documento.

## 1. O que já existe

| Camada | Arquivo | Técnica | Vida hoje |
|---|---|---|---|
| Capi 3D (rig) | `src/games/capy3d/capybara.ts` | Hierarquia de juntas (root/body/hips/torso/head/limbs), `poseCapybara()` por modo (`run/air/squash/idle/fall/fly/wave`) | Corrida, mola "jelly" (squash & stretch), piscar, panos que balançam, flash de dano (`tintCapybara`) |
| Capi 2D (canvas) | `src/games/capyrocket/engine/capySprite.ts` | Desenho procedural por camadas (perna, headgear, arma) | Pose por frame, sem blend |
| Boss 2D | `src/games/capyrocket/engine/boss.ts` | Âncora na câmera + flutuar senoidal + rajada dupla | Só 1 movimento e 1 ataque, sem telegrafar |
| Monstros da batalha | `src/components/game/MonsterAvatar.tsx`, `MonstroDisplay.tsx` | `<img>` estático / emoji com glow | **Nenhuma animação** |
| Partículas | `CombatParticles.tsx`, `LobbyParticles.tsx` | Partículas de combate/lobby | Impacto genérico |
| Keyframes globais | `src/index.css`, `tailwind.config.ts` | `float`, `popIn`, `pulse`… | Reaproveitáveis |

Pontos fortes a copiar: rig por juntas + `blend` entre poses, mola sub-amortecida para
squash & stretch (`j.vel += (goal - j.v)*220 - j.vel*13`), `tint` emissivo para hit-flash.

## 2. Lacunas (onde falta "Pokémon")

1. **Monstros/bosses de batalha são imagens estáticas** — sem idle, sem ataque, sem dano, sem derrota.
2. **Sem máquina de estados de criatura** (`idle → windup → attack → recover → hit → faint`).
3. **Boss sem telegrafia nem fases**: `updateBoss` dispara a cada `BOSS_FIRE_INTERVAL` sempre igual.
4. **Sem anticipation/overshoot/follow-through** nos ataques (só a mola do jelly).
5. **Capi 2D e 3D divergem**: duas fontes de verdade para poses.

## 3. Proposta (incremental, barata)

**A. `CreatureAnimator` (camada fina sobre `<img>`/canvas/rig)** — estados e curvas:
- `idle`: respiração (scale Y ±2%), flutuar senoidal, piscar a cada ~3,2 s (já usado no rig).
- `windup` (0,25 s): recuo + squash (anticipation) → `attack` (0,12 s): avanço + stretch → `recover`: easeOutBack (overshoot).
- `hit`: shake 8 Hz amortecido + flash branco/emissivo 0,12 s + knockback; reaproveitar `tintCapybara`.
- `faint`: tombar rotação + fade + partículas.
Implementar como hook `useCreatureAnim(state)` retornando `transform/filter` (CSS) para os avatares atuais — sem trocar assets.

**B. Boss 2D com fases e telegrafia** (`boss.ts`): enum de padrão (`double`, `low`, `sweep`), aviso visual 0,4 s (olho/boca brilha, sombra no chão) antes de disparar, troca de padrão por HP (100/66/33%), animação de entrada e de morte.

**C. Unificar poses**: extrair a tabela de poses para dados (`mode → alvo de juntas`) consumida por 3D e 2D.

**D. Orçamento de performance**: só `transform`/`opacity`/`filter`; `prefers-reduced-motion` desliga idle/shake.

## 4. Ordem sugerida

1. `useCreatureAnim` + aplicar em `MonsterAvatar` (maior ganho visual, baixo risco).
2. Hit-flash/shake integrado ao `GameLog`/`CombatParticles`.
3. Telegrafia e fases do boss em `boss.ts` (com testes em `__tests__/`).
4. Unificação de poses 2D/3D.

Restrições do projeto: nenhuma mudança toca economia/recompensas nem `supabase/` (ver `AGENTS.md`).
