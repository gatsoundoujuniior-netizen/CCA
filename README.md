# 🤖 Apprentissage API Anthropic Claude

Notebook d'apprentissage de l'API Claude d'Anthropic — de chatbot basique à moteur de données structurées.

## 📚 Ce que couvre ce notebook

| Concept | Description |
|---|---|
| **Multi-tours** | Gestion de l'historique pour des conversations avec mémoire |
| **Streaming** | Affichage de la réponse mot par mot en temps réel |
| **Prefilling** | Forcer le début de la réponse de Claude |
| **Stop Sequences** | Contrôler où Claude s'arrête de générer |
| **JSON structuré** | Extraire des données directement exploitables en code |

## 🚀 Installation

```bash
pip install anthropic python-dotenv
```

Crée un fichier `.env` à la racine :

```
ANTHROPIC_API_KEY=ta-clé-api
```

## 💡 Concept clé

> Le prefilling + stop sequences permettent de traiter Claude comme une **API de données** plutôt qu'un chatbot — les réponses sont structurées, prévisibles et directement utilisables en production.

```python
add_assistant_message(messages, "```json")       # prefilling
text = chat(messages, stop_sequences=["```"])    # stop sequence
# → JSON pur, sans bruit, parseable directement
```
