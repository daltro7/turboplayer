# 🚀 TurboPlayer VSL Studio

> Seu estúdio visual completo para criar **players de alta conversão** (estilo VTurb e Panda Video) usando qualquer vídeo do YouTube ou MP4, com **custo zero de hospedagem**.

---

## ✨ Funcionalidades do Estúdio

1. **Smart AutoPlay (Estilo VTurb):**
   * Burlar o bloqueio automático de áudio de navegadores modernos (Chrome, Safari, iOS, Android).
   * O vídeo roda em segundo plano e exibe uma capa moderna e pulsante com efeito de onda sonora: *"SEU VÍDEO JÁ COMEÇOU! Clique para ouvir"*.
   * Ao clicar, o áudio ativa instantaneamente e o vídeo pode reiniciar do segundo zero (garantindo que o lead não perca nada).

2. **Botão de Compra com Delay (Pitch Time):**
   * O botão de CTA (checkout Kiwify, Hotmart, Eduzz, etc.) fica oculto e só surge exatamente no minuto/segundo que você configurar.
   * Botão com animação pulsante de alta conversão, selo de garantia e cor personalizada.

3. **Escudo Anti-Fuga do YouTube:**
   * Camada protetora transparente sobre o vídeo para impedir que o visitante clique no logotipo do YouTube e fuja da sua página de vendas.

4. **Tela de Pausa Personalizada:**
   * Se o visitante clicar para pausar, exibe uma mensagem customizada: *"Vídeo Pausado • Clique para continuar assistindo"*.

5. **Lembrar Onde Parou (Resume Memory):**
   * Salva o segundo assistido no `localStorage`. Se o cliente recarregar a página, o vídeo continua de onde ele parou.

6. **Barra de Progresso Personalizada:**
   * Barra inferior estilizada na cor da sua marca.

7. **Preview em Tempo Real:**
   * Veja exatamente como o player se comporta antes de publicar.
   * Botão de teste rápido: **"Simular Pitch Agora"** para ver o botão de compra aparecendo na hora.
   * Modos de visualização: Computador, Tablet e Celular.

8. **Gerador de Código Embed com 1 Clique:**
   * Gera código HTML + CSS + JS autocontido e limpo.
   * Compatível com **Elementor / WordPress**, **Kiwify**, **Hotmart**, **Webflow**, **ClickFunnels** e qualquer página HTML.

9. **Gerenciador de Projetos (Salvar no Navegador):**
   * Salve múltiplas configurações de vídeos e alterne entre elas quando quiser.

---

## 💻 Como Usar

### Opção 1: Uso Imediato no seu Computador
Basta dar **dois cliques no arquivo `index.html`** dentro da pasta `vsl-player-studio`. Ele abrirá diretamente no seu navegador Chrome, Edge ou Firefox sem precisar instalar nada!

---

### Opção 2: Publicar Gratuitamente no GitHub Pages (Acessar de qualquer lugar)

1. Crie um repositório no seu GitHub (exemplo: `vsl-player-studio`).
2. Suba o arquivo `index.html` e este `README.md` para o repositório.
3. No GitHub, vá em **Settings** > **Pages**.
4. Em **Branch**, selecione `main` (ou `master`), pasta `/ (root)` e clique em **Save**.
5. Pronto! Em poucos segundos o GitHub fornecerá um link público (exemplo: `https://seu-usuario.github.io/vsl-player-studio/`) para você usar seu painel online de qualquer celular ou computador.

---

## 🛠️ Como Conectar ao Firebase (Opcional)

Se você quiser transformar este estúdio em um SaaS multi-usuário ou sincronizar os vídeos salvos em nuvem para acessar de múltiplos dispositivos:
1. Crie um projeto gratuito no [Firebase Console](https://console.firebase.google.com/).
2. Ative o **Firestore Database** e o **Firebase Authentication** (login com Google ou E-mail).
3. Adicione o script de inicialização do Firebase no final do `index.html`.
4. As funções `saveProject()` e `loadSavedProjects()` podem gravar e ler diretamente na coleção `users/{uid}/videos` do Firestore.
