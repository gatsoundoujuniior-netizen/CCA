# 🤖 Apprentissage API Anthropic Claude

Notebook d'apprentissage progressif de l'API Claude d'Anthropic — de la première requête à la génération de données structurées en production.

## 📚 Concepts couverts

### 1️⃣ Setup & Authentification
- Chargement sécurisé de la clé API via `.env` et `python-dotenv`
- Création du client Anthropic et choix du modèle

### 2️⃣ Fonctions utilitaires
Trois fonctions qui structurent toutes les interactions avec l'API :
- `add_user_message()` — ajoute un message utilisateur à l'historique
- `add_assistant_message()` — ajoute une réponse Claude à l'historique
- `chat()` — envoie l'historique à l'API et retourne la réponse

### 3️⃣ Conversation multi-tours
Gestion manuelle de l'historique des messages pour que Claude garde le contexte de toute la conversation.
```python
messages = [
  {"role": "user",      "content": "Question 1"},
  {"role": "assistant", "content": "Réponse 1"},
  {"role": "user",      "content": "Question 2"},  # Claude voit tout !
]
```

### 4️⃣ Chatbot interactif en boucle
Construction d'un chatbot complet avec `while True` + `input()` qui tourne en continu dans le terminal.

### 5️⃣ Streaming
Affichage de la réponse **mot par mot** en temps réel plutôt qu'attendre la réponse complète.
```python
with client.messages.stream(...) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

### 6️⃣ Prefilling
Forcer le début de la réponse de Claude pour éliminer tout bruit ou introduction inutile.
```python
add_assistant_message(messages, "```json")
# Claude continue directement depuis là
```

### 7️⃣ Stop Sequences
Dire à Claude de s'arrêter dès qu'il rencontre un symbole précis.
```python
chat(messages, stop_sequences=["```"])
```

### 8️⃣ Sorties JSON structurées
Combiner prefilling + stop sequences pour extraire des données **directement exploitables en code**, sans nettoyage manuel.

## 🚀 Installation

```bash
pip install anthropic python-dotenv
```

Crée un fichier `.env` à la racine :
```
ANTHROPIC_API_KEY=ta-clé-api
```

## 💡 Idée clé

> Ces techniques permettent de passer d'un chatbot qui bavarde à un **moteur de données structurées** — les réponses sont prévisibles, propres et directement utilisables en production.
