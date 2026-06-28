# LangChain Workflows - LangGraph

TP sur la création de workflows avec **LangGraph** — Master SDIA, Prof. RETAL SARA.

## Scripts

| Script | Description |
|---|---|
| `hello_graph.py` | Workflow minimal : un nœud unique qui répond "Hello World" |
| `workflows/two_step_workflow.py` | Deux nœuds en séquence : affinage du sujet puis génération d'une blague |
| `reducers_demo.py` | Démonstration des **reducers** avec `Annotated[list, add]` pour accumuler des logs |
| `message_state.py` | État de type `MessagesState` avec compteur d'étapes |
| `conditional_workflow.py` | Routage conditionnel : améliorer une blague seulement si elle ne contient pas `!` |
| `workflow_loop.py` | Boucle jusqu'à `n < 5` avec `add_conditional_edges`, export du graphe en PNG |

## Exécution

```bash
uv run python hello_graph.py
uv run python workflows/two_step_workflow.py
uv run python reducers_demo.py
uv run python message_state.py
uv run python conditional_workflow.py
uv run python workflow_loop.py
```
