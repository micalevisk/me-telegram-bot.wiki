### [Command Listener](https://github.com/micalevisk/me-telegram-bot/tree/master/micalevisk/command) Policies
> Mecanismo pensado para "facilitar" a implementação de comandos customizados para o Client.
> Faz o uso do modelo de densenvolvimento [_Convetion over Configuration_ - CoC](https://en.wikipedia.org/wiki/Convention_over_configuration)

Um **comando** é uma mensagem (texto) qualquer do Telegram que foi enviada pelo usuário autenticado pelo Client.
Essa mensagem deve ser uma palavra sem caracteres especiais que pode ser enviada para si (mensagem salva), para outro usuário/bot, para um grupo/supergrupo ou, ainda, editada em qualquer um desses chats.

Para inserir um novo comando, basta editar o código em [micalevisk/command/commands.py](https://github.com/micalevisk/me-telegram-bot/blob/master/micalevisk/command/commands.py) e implementar uma função com nome no formato: `handler_command_x`, onde `x` é obrigatoriamente a palavra que será tratado como comando. Essa função deve ter os seguintes parâmetros:
1. _client_ (`pyrogram.Client`) – The Client itself, useful when you want to call other API methods inside the update handler.
2. _update_ (`Update`) – The received update, which can be one of the many single Updates listed in the updates field you see in the [`types.Update`](https://docs.pyrogram.ml/types/Update) type.