# Assistant IA Local

Assistant IA bureau ultra-fluide avec vision écran, contrôle PC et mémoire persistante.

## Prérequis

- **Windows 10/11** (64-bit)
- **Python 3.11+** — [python.org](https://www.python.org/downloads/)
- **Node.js 20+** — [nodejs.org](https://nodejs.org/)
- **Ollama** — [ollama.com](https://ollama.com/)

---

## Installation en 3 commandes

```bash
# 1. Installer les dépendances Python
pip install -r backend/requirements.txt

# 2. Télécharger le modèle IA et installer les dépendances Node
ollama pull deepseek-coder-v2 && npm install

# 3. Lancer l'application
npm start
```

---

## Architecture

```
assistant/
├── electron/           → Interface Electron (TypeScript + TailwindCSS)
│   ├── main.ts         → Processus principal (fenêtre, tray, shortcuts)
│   ├── preload.ts      → Pont sécurisé entre main et renderer
│   ├── renderer.ts     → Logique UI (WebSocket, messages, conversations)
│   ├── index.html      → Structure HTML de l'interface
│   └── styles.css      → Thème sombre glassmorphism
├── backend/            → Backend Python
│   ├── main.py         → Serveur WebSocket (port 8765)
│   ├── ai.py           → Client Ollama (génération IA)
│   ├── screen.py       → Capture d'écran (mss)
│   └── memory.py       → Mémoire persistante (SQLite)
├── package.json        → Config Node/Electron
├── tsconfig.json       → Config TypeScript
└── requirements.txt    → Dépendances Python
```

## Raccourci global

**CTRL + ESPACE** — Ouvre/ferme l'assistant depuis n'importe où

## Fonctionnalités

| Fonctionnalité           | Description                                          |
|--------------------------|------------------------------------------------------|
| 💬 Chat IA               | Réponses en français, spécialisé programmation       |
| 👁️ Vision                | Capture l'écran et l'envoie à l'IA pour analyse      |
| 📝 Mémoire               | Conversations persistantes entre sessions (SQLite)   |
| ⌨️ Raccourci global      | CTRL+ESPACE pour ouvrir/fermer                       |
| 🎨 Interface moderne     | Glassmorphism, thème sombre, animations fluides      |
| 📋 Copier le code        | Bouton copier sur chaque bloc de code                |
| 🔄 Reconnexion auto      | Reconnexion automatique si le backend redémarre      |

## Commandes disponibles

```bash
npm start          # Compiler et lancer en mode dev
npm run dev        # Mode développement avec rechargement auto
npm run build:win  # Générer l'installateur Windows (.exe)
```

## Configuration

Pour changer le modèle IA, modifiez `backend/ai.py` :

```python
DEFAULT_MODEL = "llama3.1"  # ou tout autre modèle Ollama
```

Modèles recommandés :
- `deepseek-coder-v2` — Excellent pour le code (défaut)
- `llama3.1` — Usage général
- `qwen2.5-coder:7b` — Plus léger, bon pour le code

## Dépannage

**Backend ne démarre pas :**
```bash
cd backend && python main.py
```

**Ollama non trouvé :**
```bash
ollama serve  # Démarrer Ollama manuellement
```

**Modèle non disponible :**
```bash
ollama pull deepseek-coder-v2
```
