# LBK-12C, Freelancer Pricing Calculator

Calculadora de preço para designers freelancer em forma de dispositivo 3D (React 18 + React Three Fiber + modelo GLB feito no Blender), com fallback 2D em CSS quando não há WebGL. No ar em https://lbk-12c.leobecker.com (nginx estático, deploy manual).

## Comandos
- `pnpm install`: instalar (lockfile do pnpm; `pnpm-workspace.yaml` restringe binários nativos a linux/win32 e glibc).
- `pnpm dev`: http://localhost:5173 (pula para a 5174 se a 5173 estiver ocupada). `?edit=1` na URL abre o editor de layout (leva, gizmos, orbit).
- `pnpm build`: `vite build` para `dist/`. É a única checagem: não há testes, lint nem typecheck (o esbuild não confere tipos).

## Documentação
- Visão geral, arquitetura e operação: `docs/README.md`
- Decisões: `docs/adr/` (leia o ADR aceito mais recente do assunto antes de mudar arquitetura)
- Modelo 3D (mapa de nós e convenções): `MODEL_INTEGRATION.md`
- Handbook LBK: `lbk-vault:LBK/Padrão de conhecimento.md`. Nota central do sistema no vault, com a infraestrutura e o uuid do deploy (ficam lá, não aqui): `lbk-vault:Projects/lbk-12c/lbk-12c.md`

## Publicar
1. A branch local de trabalho é `feat/blender-glb-model`, que acompanha `origin/main`. Levar à `main` com `git push origin HEAD:main`. O push sozinho NÃO publica (sem webhook).
2. Antes de mudança arriscada, criar tag de rollback no commit que está no ar (precedente: `pre-drag-rotate`).
3. Deploy manual do app `lbk-12c` no Coolify (dados na nota central do vault). O build usa o `Dockerfile` do repo.
4. Conferir: `/` 200 com os headers de segurança e `/models/lbk12c.glb` 200 como `model/gltf-binary`, com o arquivo inteiro.

## Regras deste repositório
- O repositório é PÚBLICO: nada de infraestrutura interna (uuid, IP, túnel, nome de máquina) em arquivo versionado, README incluído.
- Dependências 3D fixas no ecossistema do React 18 (`three` 0.169, `@react-three/fiber` 8, `drei` 9, `postprocessing` 2). R3F 9 exige React 19 e arrisca Radix e MUI: não subir sem pedido do Leo.
- Docker: o estágio de build tem de ser glibc (`node:20-bookworm-slim`). Alpine/musl quebra, porque o lockfile só resolve o rollup nativo glibc.
- `nginx.conf`: `add_header` só no nível `server`. Um `add_header` dentro de `location` descarta os headers de segurança herdados; nas locations, só `expires`. Recurso externo novo (fonte, script, beacon) precisa entrar na CSP de lá.
- Preços calibrados ao mercado brasileiro (não converter de dólar) em `src/app/components/calculator/pricing.ts`; o 3D usa o mesmo arquivo pelo `CalculatorContext`.
- O flat (`src/app/components/calculator/`) é o `Fallback2D` sem WebGL: não apagar. `src/imports/Frame1/svg-hvxqzxl2ae.ts` também está em uso.
- Layout: o Leo ajusta em `?edit=1` e cola o JSON do botão "Copiar layout (p/ congelar)"; congelar em `DEFAULT_LAYOUT` (`calculator3d/layout.ts`). Não dá para ler o localStorage do navegador dele.
- Geometria do aparelho muda no Blender (arquivos `.blend` fora do repo, na pasta do projeto no PC do Leo) e volta como GLB em `public/models/lbk12c.glb`; mapa de nós e convenções em `MODEL_INTEGRATION.md`. Conteúdo da tela é overlay R3F, não está no GLB.
- Teste visual headless: Chrome `--headless=new --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist`, cliques via CDP `Input.dispatchMouseEvent`. Conta de controle: LP + Sênior + Médio + Média = 5.670. O SwiftShader roda a ~3 FPS (esperar uns 6 s pelo repouso das molas) e distorce reflexo, environment e fundo: isso só se valida na GPU do Leo.
