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

Mais...

- Mensagens de erro em português
  - Unique key constraint

**Requisitos secundários:**

  - Permitir ao recrutador editar posts recém-criados [issue #11](../../issues/11)
    - Mais complicado do que parece, seria necessário associar o acesso a um "guest user" criado no momento da postagem;
    - Guest user ficaria salvo no navegador ou via cookie ou via registro ativo pelo frontend;

## Entidades (rascunho)

Link complementar google drive: https://docs.google.com/document/d/1hrbZnTeRV-PXyqZlpcKmJaU2NCmX51NLtljznjlk_3Y/edit#heading=h.j8931ty71ggc

Sugestão de exemplo: React vagas brasil - https://github.com/react-brasil/vagas/labels

(isto não é uma especificação exata, apenas um guia)

Tudo tem data de criação e atualização e id de usuário que criou.

**VAGA**  
Recrutador (e dados adicionais deste)  
Descrição  
Tags (many to many)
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

**TAG DA VAGA**  
Nome  
Tipo
  - Tipo de contratação (clt pj)
  - Experiência (jr sr pleno outro)
  - Local de trabalho (presencial remoto)
  - Tecnologia ou tipo de cargo (preenchimento livre. Ex: python, tech lead...)
  - Outro

Requisito: Exigir na vaga ao menos 1 tag de tipo experiência, 1 tipo de contratação e 1 local de trabalho. Pode ter mais de 1 de cada tipo.

**COMENTÁRIOS**  
Comunicação interna dos avaliadores. Texto livre + usuário + timestamp.



**DISPAROS**  (acho interessante manter o histórico das mensagens disparadas no banco)  
Modal  
Timestamp  
Conteúdo  
Destino...  