# Sistema Financeiro

Aplicação de terminal para registrar receitas, despesas, listar movimentações, ver resumo financeiro e converter dólar para real.

## Como executar

1. Instale Python 3.8 ou superior.
2. Extraia o arquivo ZIP.
3. Abra o terminal dentro da pasta extraída.
4. Execute:

```powershell
python main.py
```

Se o comando `python` não funcionar no Windows, tente:

```powershell
py main.py
```

## Observações

- O projeto não precisa instalar bibliotecas externas.
- A conversão de dólar tenta consultar a cotação pela internet.
- Se a internet ou a API estiver indisponível, o sistema pede a cotação manualmente e continua funcionando.
- As movimentações ficam salvas no arquivo `movimentacoes.json`, na mesma pasta do programa.
