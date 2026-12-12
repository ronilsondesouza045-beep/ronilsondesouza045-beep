# roni_ofc // cracked games & mod menus

Trabalho com **builds cracked de loaders/cheats** (FiveM/GTA V), **mod menus** e
**reversing de binários**. A ideia aqui é abrir o conhecimento: quem quer aprender
cracked, bypass de licença ou mod menu pode chamar no Discord.

## O que eu faço

- **Cracked de loaders** — KeyAuth (init/login), parser de resposta, assinatura,
  anti-tamper, HWID.
- **Mod menus** — overlay ImGui, hook de Present (D3D11/12), ESP, aimbot, trigger,
  input.
- **Reversing x64** — PE, strings, xrefs, PEB, IDA/Ghidra/x64dbg.
- **FiveM/GTA V** — builds, offsets, injeção e overlay.

## Como é feito (guia aberto)

O guia completo, do recon ao mod menu, está no repo do painel:

**https://github.com/ronilsondesouza045-beep/rattz-panel/blob/main/CRACKING.md**

Resumo do fluxo de crack:

1. **Recon** — PE, imports, strings, bibliotecas, funções de auth.
2. **Gate** — achar o flag e o branch que separam logado de tela de key.
3. **Bypass** — forçar o caminho pós-login ou o parser de resposta.
4. **Anti-tamper** — achar timeouts/watchdogs e neutralizar o exit.
5. **Validar** — testar com o jogo aberto, sem alt-tab.

Como criar um mod menu:

- Escolher engine/alvo: UE4/UE5, Unity (Mono/IL2CPP), GTA V/FiveM (RAGE).
- SDK e offsets, pointer chains, hook de Present.
- Overlay com ImGui, menu, ESP, aimbot, trigger.
- External (RPM/WPM) vs internal (DLL/manual map).
- Anti-cheat: EAC, BattlEye, VAC, Vanguard — estudo e risco.

## Projetos

- **RATTZ PANEL** — site com builds cracked de FiveM + guia:
  https://ronilsondesouza045-beep.github.io/rattz-panel/

## Quer aprender ou apoiar?

- **Discord:** `roni_ofc`
- **GitHub:** https://github.com/ronilsondesouza045-beep
- **Site:** https://ronilsondesouza045-beep.github.io/rattz-panel/

Quem quiser aprender cracked/mod menu, tirar dúvida ou apoiar os projetos de jogos
cracked, chama no Discord.
