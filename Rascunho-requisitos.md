## Requisitos

- Recrutador submete a vaga em página pública
- Acesso interno
    - Avaliação da vaga (pelos avaliadores)
      - Aprova/reprova
      - Comentários
    - Avaliadores também podem criar vagas
- Disparos
    - Email para avaliadores quando tem vaga nova
    - E-mail para recrutadores quando a vaga é aprovada
    - Publicação no Discord (bot)

## Requisitos "implícitos" 

- Cadastro de usuários e autenticação
- Perfis de usuários
    - Recrutador guest
    - Avaliador
    - Admin (pode adicionar novos avaliadores)
- Fluxo de autenticação
    - Oauth (github)?
    - Email?
- Disparo de email
- Disparo de mensagem discord

## Entidades (rascunho)

(isto não é uma especificação de quais tabelas vai ter ou exatamente quais campos elas possuirão, é apenas um rascunho que não é pra ser seguido à risca)

Tudo tem data de criação e atualização e id de usuário que criou.

**VAGA**  
Recrutador (e dados adicionais deste)  
Descrição  
Tags  
Status (máquina de estado)  
Comentários (lista)  

A vaga possui uma "máquina de estados / workflow".

**ESTADOS DA VAGA**  
Em avaliação  
Cancelada (pelo recrutador)  
Aprovada (pelo avaliador)  
Reprovada (pelo avaliador)  

(não vai haver conceito de "expiração de vaga", envio único de notificações)  

**LOG DA VAGA (histórico de ações da vaga)**  
Timestamp  
Usuário  
Tipo de Ação  
 - Criada  
 - Transições de status (Aprovada, Reprovada)  
 - Disparos (Disparado e-mail, disparado discord)  

**DISPAROS**  (acho interessante manter o histórico das mensagens disparadas no banco)  
Modal  
Timestamp  
Conteúdo  
Destino...  