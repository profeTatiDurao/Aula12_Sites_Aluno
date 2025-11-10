<!-- Botão flutuante do chat -->
  <button id="chat-toggle" title="Tem dúvidas ou precisa de ajuda?">💬</button>

  <!-- Caixa do chat -->
  <div id="chatbot" class="hidden">
    <div id="chat-header">Assistente 🤖</div>
    <div id="chat-body">
      <div class="chat-message bot">Olá! 👋 Sou o assistente do site. Posso te ajudar com informações sobre os jogos, o criador ou a inscrição.</div>
    </div>
    <form id="chat-form">
      <input type="text" id="chat-input" placeholder="Digite sua mensagem..." required>
      <button type="submit">Enviar</button>
    </form>
  </div>

style:


/* Botão flutuante */
#chat-toggle {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background-color: #8d8d8e;
  color: #111;
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  font-size: 1.5rem;
  cursor: pointer;
  z-index: 1001; /**/
  /* 
    0 → deslocamento horizontal (sem mover para os lados)
    0 → deslocamento vertical (sem mover para cima/baixo)
    10px → raio de desfoque (define o quão suave é a sombra)
    rgba(0, 255, 255, 0.5) → cor da sombra (ciano com 50% de transparência)
    */
  /*box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);*/
}


/* ===== CHATBOT ===== */
#chatbot {
  position: fixed;
  bottom: 90px;
  right: 20px;
  width: 320px;
  max-height: 400px;
  background: #8d8d8e;
  color: #f2f2f2;
  border: 2px solid #8d8d8e;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 0 15px rgba(0, 255, 255, 0.4);
  z-index: 1000;
}

#chat-header {
  background: #8d8d8e;
  color: #111;
  padding: 0.8rem;
  text-align: center;
  font-weight: bold;
}

#chat-body {
  flex-grow: 1;
  padding: 0.8rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  font-size: 0.9rem;
}

/* Rolagem suave */
#chat-body::-webkit-scrollbar {
  width: 6px;
}
#chat-body::-webkit-scrollbar-thumb {
  background-color: #eb05b1; /**/
  border-radius: 3px;
}

.chat-message {
  padding: 0.5rem 0.8rem;
  border-radius: 10px;
  max-width: 80%;
  word-wrap: break-word; /**/
}

.chat-message.user {
  background-color: #eb05b1;
  color: #111;
  align-self: flex-end;
}

.chat-message.bot {
  background-color: #eb05b1;
  border: 1px solid #00ffff;
  align-self: flex-start;
}

#chat-form {
  display: flex;
  border-top: 1px solid #00ffff;
}

#chat-input {
  flex-grow: 1;/**/
 
  padding: 0.7rem;
  border: none;
  background: #17d506;
  color: #fff;
}

#chat-form button {
  background: #ee6802;
  color: #111;
  border: none;
  padding: 0.5rem 1rem;
  cursor: pointer;
  font-weight: bold;
  
}

#chat-form button:hover {
  background: #04cccc;
}



