# Instrucoes para agentes

## Visao geral

- Este e um projeto didatico de uma API FastAPI com frontend estatico para atividades extracurriculares.
- O backend esta em [src/app.py](src/app.py); a interface esta em [src/static/index.html](src/static/index.html), [src/static/app.js](src/static/app.js) e [src/static/styles.css](src/static/styles.css).
- A documentacao funcional e a lista de endpoints estao em [src/README.md](src/README.md). Consulte-a antes de alterar o contrato HTTP.

## Desenvolvimento

- Instale as dependencias com `pip install -r requirements.txt`.
- Execute localmente com `uvicorn src.app:app --reload --reload-include src/static/*` ou use a configuracao em [.vscode/launch.json](.vscode/launch.json).
- Execute `pytest` para verificar testes. Atualmente nao ha testes no repositorio; adicione testes focados ao introduzir comportamento relevante.
- Nao ha lint ou formatador configurado no projeto. Evite adicionar ferramentas ou alterar a configuracao sem necessidade.

## Convencoes e limites

- Preserve os handlers FastAPI sincronos e a estrutura simples de dados existente, salvo quando a tarefa exigir uma mudanca arquitetural.
- `activities` e um dicionario em memoria: nomes de atividades sao suas chaves e os participantes sao emails em listas. Os dados reiniciam quando o processo reinicia.
- O frontend usa JavaScript vanilla e `fetch` no mesmo host; nao introduza bundler, framework ou etapa de build sem uma decisao explicita.
- Ao alterar uma rota, atualize [src/README.md](src/README.md) e considere o comportamento documentado pela API.
- Ao renderizar dados vindos da API no frontend, prefira APIs seguras do DOM a interpolacao em `innerHTML` se esses dados puderem deixar de ser totalmente confiaveis.
- Mudancas de inscricao devem preservar as validacoes existentes de atividade inexistente e inscricao duplicada e devem considerar capacidade e concorrencia quando passarem a ser implementadas.

## Validacao

- Para mudancas no backend, rode `pytest` e, quando aplicavel, verifique manualmente `/docs`, `GET /activities` e `POST /activities/{activity_name}/signup`.
- Para mudancas no frontend, execute o servidor local e teste carregamento, listagem e envio do formulario no navegador; confirme tambem que a interface reflete a disponibilidade apos uma inscricao.
- Nao assuma persistencia: qualquer teste ou funcionalidade que dependa de dados entre reinicializacoes precisa de uma camada de armazenamento explicita.