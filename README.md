

<h1 align="center">Nimbus</h1>

<p align="center">
  <b>Un assistant RAG pour mieux comprendre l'épargne</b><br>
  Projet de Master ID · IA générative & LLM · IAE Grenoble · Décembre 2026<br>
</p>

---

## 💡 Le projet

Nimbus répond aux questions d'une personne qui veut épargner : comment choisir un placement, combien coûtent les frais, comment éviter les arnaques.

Il s'appuie sur 5 documents publics de l'Autorité des marchés financiers (AMF). Il cite le fichier et la page utilisés, et sa consigne est de dire qu'il ne trouve pas l'information quand elle n'est pas dans les documents.

## 📁 Contenu du dossier

| Fichier | Description |
|---|---|
| `Projet_RAG_Notebook_Ashani_GOBALASAMY_Brinel_NZINGA.ipynb` | Le code complet et les résultats |
| `Rapport_RAG_Brinel_NZINGA_Ashani_GOBALASAMY.pdf` | Le rapport (2 pages maximum) |
| `questions_test.json` | Les 12 questions de test, dont 2 hors corpus |
| `corpus/` | Les 5 PDF de l'AMF |

## ⚙️ Fonctionnement

1. **Lecture** : le texte des PDF est extrait page par page.
2. **Découpage** : chaque page est coupée en morceaux (chunks).
3. **Recherche** : ChromaDB retrouve les morceaux les plus proches de la question.
4. **Réponse** : le modèle répond à partir de ces morceaux et cite ses sources.

| Élément | Outil |
|---|---|
| Modèle de langage | Qwen2.5-3B-Instruct |
| Embeddings | paraphrase-multilingual-MiniLM-L12-v2 |
| Base vectorielle | ChromaDB |
| Découpage | LangChain |
| Interface | Gradio |

## 🚀 Lancer le projet

1. Ouvrir le notebook dans Google Colab.
2. Choisir un GPU : **Exécution > Modifier le type d'exécution > T4 GPU**.
3. Dans les fichiers de Colab, créer un dossier `corpus` et y importer les 5 PDF fournis.
4. Cliquer sur **Tout exécuter**.

Aucune clé d'API n'est nécessaire : le modèle tourne directement dans Colab.

## 📚 Sources

| Document de l'AMF | Fichier |
|---|---|
| Investir votre épargne (2023) | `INVESTIR_VOTRE_EPARGNE_2023_DEF_0.pdf` |
| Les frais liés à vos investissements financiers (2023) | `les-frais-des-placements-financiers-2023.pdf` |
| Éviter les arnaques (AMF/INC, 2023) | `2023_eviter_les_arnaques.pdf` |
| Investir en actions (AMF/INC, 2023) | `2023_investir_en_actions.pdf` |
| Crypto-monnaies : attention aux arnaques ! (2026) | `<<_Crypto-monnaies_>>_(bitcoin,_etc_)__attention_aux_arnaques_!.pdf` |

© Autorité des marchés financiers – droits réservés. Documents réutilisés à des fins éducatives. Les liens sont dans la cellule 1 du notebook.

> Nimbus est un projet étudiant. Il ne donne pas de conseil financier personnalisé.
