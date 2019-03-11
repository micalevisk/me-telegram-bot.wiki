# me-telegram-bot wiki

## running
```bash
pip3 install pipenv
pipenv run python3 setup.py
```

## available commands
| command | description | where |
|:-------:|-------------|-------|
| `!teste` | retorna uma mensagem de teste para _Saved Messages_ | qualquer chat |
| `!tags`  | retorna todas as _hashtags_ encontradas em _Saved Messages_ para _Saved Messages_ | chat _Saved Messages_ |
| `!admins` | cita todos os admins do chat onde mensagem foi enviada, dando prioridade aos que entraram recentemente ou estão online | qualquer chat |
| `!as <url> <text>` | simula o <kbd>ctrl + k</kbd>; criar link | qualquer chat |
| `!tmp <segs> <text>` | retorna uma mensagem com o **text** fornecido e agendada para apagar após **segs** segundos | chat privados
