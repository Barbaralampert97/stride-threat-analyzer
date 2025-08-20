# STRIDE Threat Analyzer

Projeto de aprendizado de modelagem de ameaças STRIDE utilizando FastAPI e visualização com Cytoscape.

**Objetivo:**  
Analisar aplicações fornecidas pelo usuário e gerar um modelo de ameaças STRIDE em formato JSON e grafo interativo.

**Tecnologias utilizadas:**  
- Python 3
- FastAPI
- Azure OpenAI (ChatGPT)
- Cytoscape.js
- Bootstrap 5

**Instruções para rodar localmente:**

1. Clone o repositório:
   ```bash
   git clone https://github.com/Barbaralampert97/stride-threat-analyzer.git
   cd stride-threat-analyzer/backend

2. Crie um ambiente virtual:
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

3. Instale as dependências:
pip install -r requirements.txt

4. Crie o arquivo .env com suas chaves da Azure OpenAI:
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_API_BASE=...
AZURE_OPENAI_API_VERSION=...
AZURE_OPENAI_DEPLOYMENT_NAME=...

5. Execute o backend:

uvicorn main:app --reload --port 8001

6. Abra o frontend/index.html no navegador.
Aviso de uso:
Este projeto é uma cópia de estudo para aprendizado do curso de Machine Learning da D.I.O. Não deve ser usado em produção ou exposto com chaves privadas.
