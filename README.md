# Ótica Íris

Ótica fictícia em Curitiba. O título fica embaçado e só entra em foco através das lentes dos óculos, que seguem o mouse. Provador com 4 formatos e 5 cores que monta a mensagem de WhatsApp.

Site de portfólio com marca, pessoas, endereço e preços fictícios. Fotos do Pexels.

**Ver online:** https://vinisvinig.github.io/otica-iris/

![Abertura no desktop](previews/hero-desktop.png)

## Como editar

- `index.html` é o site pronto, num arquivo só (imagens e fontes embutidas).
- O código editável está em `fonte/src/index.src.html` (imagens em `fonte/assets/`).
- Para gerar o `index.html` de novo: dentro de `fonte/`, rode `python3 build.py .` (no Brasa, acrescente a pasta com `node_modules` de three@0.165.0 e esbuild) e copie o `fonte/index.html` gerado para a raiz.
- WhatsApp: troque `const WHATSAPP=''` pelo número (ex.: `'5511999999999'`). Vazio, os botões mostram um aviso de demonstração.
