# AGENTE TRIPLO — Jogo de Dedução Social Online P2P

Versão web completa (HTML único) baseada na engenharia reversa de **Triple Agent** (`D:\x.apk`), no mesmo formato P2P sem servidor do **RAIO-X**, rodando 100% no navegador com multiplayer online via WebRTC (**PeerJS**).

## Recursos incluídos (tudo desbloqueado)
- **3 Modos de Jogo**:
  - **Online P2P (WebRTC)**: Crie uma sala com código de 4 letras e cada jogador vê seu papel e operações secretas no próprio celular/PC.
  - **Local (1 Celular / Passa-o-Celular)**: Tela de proteção "Segure para revelar" fiel ao jogo original.
  - **Solo vs Bots**: Jogue imediatamente contra bots com decisões de operações e votação.
- **Todos os 8 Papéis** (2 básicos + 6 especiais): Agente do Serviço, Agente da VIRUS, Agente Renegado, Agente Triplo, Agente Infiltrado, Agente Suspeito, Lealista do Serviço e Lealista da VIRUS — com modos *Desativado*, *Balanceado (curva Gaussiana original)* e *Personalizado*.
- **Todas as 15 Operações Ativas** (10 Base + 5 Deep Cover): Rancor, Paixão, Bode Expiatório, Agente Adormecido, Dica Secreta, Dica Anônima, Confissão, Inteligência Secreta, Fotografias Antigas, Inteligência Dinamarquesa, Troca de Espiões, Desertor, Disfarce Profundo, Encontro Infeliz e Prova Incriminadora.
- **4 Presets** (*Iniciante*, *Jogo Completo*, *Sem Trocas*, *Sem Agendas Ocultas*) + ativação individual de cada operação.
- **Fases completas**: Briefing Secreto → Operações (com limite original de 33% ocultas) → Discussão (timer 120s + chat online) → Votação Secreta (simultânea no online!) → Apuração Animada das Cédulas → Revelação Final & Dossiê de Status.
- **Efeitos sonoros procedurais** (Web Audio API: carimbo, máquina de escrever, relógio, martelo, alerta, transição).

## Como publicar no GitHub Pages
1. Suba `index.html` (e opcionalmente este `README.md`) na raiz da branch `main` de um repositório público no GitHub.
2. Acesse **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Salve e aguarde ~1 minuto para o link ficar online.
