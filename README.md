# Totem de atendimento · FastAPI

Protótipo independente de um painel de espera com dados simulados. Ao consultar uma senha, a pessoa vê a posição na fila, o status e uma estimativa de tempo. Use apenas dados fictícios.

## Experimente localmente

Na raiz do projeto, com Python 3.11 e um ambiente virtual ativo, execute

~~~sh
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
~~~

Abra [o painel](http://127.0.0.1:8000/) e informe **VD-104**. Para explorar os contratos da API, abra o [Swagger UI](http://127.0.0.1:8000/docs).

| Rota POST | Corpo JSON | Objetivo |
| --- | --- | --- |
| /api/consultar-senha | `{"senha":"VD-104"}` | Consultar posição e resumo da fila |
| /api/tirar-duvida | `{"senha":"VD-104","duvida":"Como acompanho a chamada?"}` | Perguntar sobre a espera |

## Decisões de implementação

- [Rotas FastAPI](app.py) validam a entrada e montam a resposta. Experimente uma senha vazia ou inexistente para ver como a API sinaliza o erro com **ok** igual a **false**.
- [Simulador](services/hospital_mock.py) mantém a fila separada da camada HTTP.
- [Serviço de mensagens](services/kimi_service.py) concentra a integração opcional com a Moonshot. Para testar sem enviar informações ao provedor, deixe a variável MOONSHOT_API_KEY vazia.

Este projeto é uma demonstração técnica sem vínculo oficial com a instituição citada. Não use para atendimento real.