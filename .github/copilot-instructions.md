## Objetivo
Fornecer instruções concisas para agentes de IA (Copilot / bots) trabalharem produtivamente neste repositório SmartOffice.

## Visão geral do projeto (big picture)
- Este repositório contém um gerador de dados de sensores (`simulador_smart_office.py`), um notebook analítico (`analise_smart_office.ipynb`) e o dataset resultante (`smart_office_data.csv`).
- Fluxo de dados principal: `simulador_smart_office.py` -> gera um DataFrame com colunas `timestamp, sensor_id, sensor_type, value` -> salva em `smart_office_data.csv` -> usado por `analise_smart_office.ipynb` para análises/visualizações.

## Componentes principais
- `simulador_smart_office.py` — função pública `generate(start, days=7, freq='15T')` que produz o dataset. Sensores são definidos por salas (ex.: `SalaA_TEMP_1`, `SalaB_LUX_1`, `SalaC_OCC_1`).
- `analise_smart_office.ipynb` — notebook com análises exploratórias (usar Jupyter para abrir/rodar). Não há um runner/CLI formal além do `if __name__ == '__main__'` no simulador.

## Padrões e convenções do projeto
- Nomes de sensor: `<Sala>_<TYPE>_<N>` (ex.: `SalaA_TEMP_1`). Tipos: `temperature`, `luminosity`, `occupancy`.
- CSV de saída: `smart_office_data.csv` com colunas esperadas: `timestamp, sensor_id, sensor_type, value`.
- Frequência padrão: `15T` (15 minutos). A função `generate` aceita `freq` compatível com `pandas.date_range`.
- Reprodutibilidade: o gerador usa funções aleatórias do NumPy sem semente global — tarefas que exigem resultados reproduzíveis devem adicionar `np.random.seed(...)` explicitamente antes de chamar `generate`.

## Comandos úteis (developer workflows)
- Gerar dados (executar localmente):
  ```powershell
  python simulador_smart_office.py
  ```
  Isso cria/atualiza `smart_office_data.csv` no diretório do projeto.
- Abrir notebook:
  ```powershell
  jupyter notebook analise_smart_office.ipynb
  ```

## Exemplos de mudanças comuns e como implementá-las
- Para adicionar uma nova sala ou sensor: editar a lista `rooms` e/ou o bloco que popula `sensor_defs` em `simulador_smart_office.py`.
- Para mudar granularidade de tempo: chamar `generate(..., freq='5T')` ou alterar o argumento `freq` no `__main__`.
- Para tornar o gerador determinístico (útil em testes): adicionar `np.random.seed(12345)` no topo da função `generate` ou antes de chamá-la.

## Integrações e dependências
- Dependências principais (inferidas do código): `pandas`, `numpy`. Não há arquivo `requirements.txt`; ao trabalhar com ambiente novo, instale pelo pip:
  ```powershell
  pip install pandas numpy
  ```

## Pontos de atenção / limitações descobertas
- Não existem testes automatizados nem CI configurado. Mudanças que alterem a forma/colunas do CSV podem quebrar o notebook. Verifique `analise_smart_office.ipynb` após alterações de schema.
- Sem manifestos de dependência (requirements/pyproject); ao adicionar bibliotecas, considere incluir um `requirements.txt`.

## Exemplos rápidos para o agente (prompts acionáveis)
- "Quais arquivos eu devo editar para adicionar um sensor de CO2 por sala?" -> editar `simulador_smart_office.py`: adicionar `'co2'` ao `sensor_defs` e definir geração de valores.
- "Como tornar os dados reproduzíveis para testes unitários?" -> inserir `np.random.seed(...)` antes de `generate()` ou expor um parâmetro `seed` na função `generate`.

## Onde procurar mais detalhes
- Abrir `simulador_smart_office.py` para ver a lógica de geração hora-a-hora e probabilidades de ocupação.
- Verificar `analise_smart_office.ipynb` para exemplos de colunas e visualizações que dependem do formato atual do CSV.

---
Se quiser, posso ajustar esse arquivo com exemplos de prompt mais específicos, adicionar um `requirements.txt` ou tornar o gerador determinístico e testável — diga o que prefere. 
