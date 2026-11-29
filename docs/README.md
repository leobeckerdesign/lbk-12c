---
owner: Leo Becker
review_after: '2027-05-28'
---
# LBK-12C, Freelancer Pricing Calculator

## O que é

Calculadora de preço para designers freelancer em forma de um dispositivo 3D que se opera de verdade: girar os knobs, apertar as teclas de serviço e ver o display dot-matrix rolar até o preço. Os valores são calibrados ao mercado de design brasileiro. Pública, sem login, em https://lbk-12c.leobecker.com.

## Arquitetura

Site estático: Vite 6, React 18 e TypeScript, com Tailwind CSS v4.

| Parte | Onde | Papel |
|---|---|---|
| Regra de preço | `src/app/components/calculator/pricing.ts` | Preço base por serviço e porte do cliente, multiplicadores de senioridade e de vontade de pegar o trabalho. Fonte única para as duas versões |
| Versão 3D | `src/app/components/calculator3d/` | React Three Fiber 8 com `drei`, `postprocessing` e `react-spring`. `Scene.tsx` monta o canvas, a câmera e a rotação; `DeviceGLB.tsx` carrega o modelo e liga knobs, teclas e LEDs ao estado; `ScreenReadout.tsx` desenha o display como overlay; `CalculatorContext.tsx` guarda o estado; `layout.ts` tem o `DEFAULT_LAYOUT` |
| Versão 2D | `src/app/components/calculator/` | O `Fallback2D` em CSS, que entra sozinho quando não há WebGL |
| Modelo 3D | `public/models/lbk12c.glb` | Modelado no Blender e exportado como um GLB único. Mapa de nós e convenções em `MODEL_INTEGRATION.md`, na raiz |

As dependências 3D ficam no ecossistema do React 18 (`three` 0.169, `@react-three/fiber` 8, `drei` 9, `postprocessing` 2): o R3F 9 exige React 19.

O editor de layout abre com `?edit=1` na URL (sliders, gizmos e orbit). O layout ajustado ali é copiado pelo botão "Copiar layout (p/ congelar)" e congelado em `DEFAULT_LAYOUT`.

## Onde roda

- Produção: https://lbk-12c.leobecker.com
- Container de duas etapas pelo `Dockerfile`: build em Node 20 sobre glibc (bookworm) e runtime `nginx` servindo `dist/`. O `nginx.conf` traz os headers de segurança e a CSP no nível `server`.
- Deploy manual, sem webhook. Os dados internos de infraestrutura ficam no ponteiro do sistema no vault, `lbk-vault:Projects/lbk-12c/lbk-12c.md`, porque este repositório é público.

## Operação

- **Publicar:** seção Publicar do `AGENTS.md`.
- **Conferir depois do deploy:** `/` responde 200 com os headers de segurança, e `/models/lbk12c.glb` responde 200 como `model/gltf-binary`, com o arquivo inteiro.
- **Voltar versão:** antes de mudança arriscada cria-se uma tag de rollback no commit que está no ar (existe `pre-drag-rotate`); para voltar, publicar o commit da tag.
- **Checagem local:** `pnpm build` é a única; não há teste, lint nem typecheck.
- **Teste visual headless:** Chrome com SwiftShader (flags no `AGENTS.md`). Conta de controle: LP, Sênior, Médio e Média dão 5.670. Reflexo, environment e fundo só se validam numa GPU de verdade.

## Decisões

Lista em `adr/`. Ainda não há ADR registrado.
