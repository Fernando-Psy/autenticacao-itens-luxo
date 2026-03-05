📋 RESUMO EXECUTIVO

Desenvolvimento de um sistema proprietário de autenticação de bolsas de luxo que combina uma camada de detecção visual (RT-DETR) com uma camada de raciocínio especializado (LLM local) para alcançar alta precisão (~95%). O sistema inclui um pipeline de web scraping para construção de dataset, uma API backend em FastAPI, um dashboard administrativo em Next.js 14, e é totalmente containerizado com Docker.

🎯 OBJETIVO DO PROJETO

Criar uma ferramenta de autenticação automatizada e confiável para itens de luxo (inicialmente bolsas) que reduza a dependência de especialistas humanos, aumente a velocidade de verificação e estabeleça um padrão técnico replicável para a empresa. O sistema deve analisar imagens e metadados fornecidos, processá-los através de modelos de IA especializados e retornar um veredito de autenticidade com um nível de confiança.

✅ REQUISITOS FUNCIONAIS

Gestão de Dataset (Pipeline de Scraping)

RF-01: Sistema deve coletar imagens e metadados de fontes web pré-definidas (ex: sites de leilão, marketplaces de luxo).
RF-02: Pipeline deve classificar e rotular automaticamente imagens como "autêntica" ou "falsa" baseado na fonte (suposição inicial).
RF-03: Sistema deve armazenar imagens localmente (ou em bucket S3/equivalente) e metadados estruturados no banco de dados.
RF-04: Interface para disparar, monitorar e gerenciar execuções do scraper.

Processamento de Autenticação (Core IA)

RF-05: Endpoint de API para receber uma ou mais imagens de um item e metadados opcionais (marca, modelo, etc.).
RF-06: Execução do modelo RT-DETR para análise visual, extraindo features e gerando um escore preliminar de autenticidade.
RF-07: Processamento do contexto (imagens, escore visual, metadados) por um LLM fine-tuned/prompt-engineered com conhecimento de especialista.
RF-08: Geração de um veredito final ("Autêntico", "Falso", "Inconclusivo") com um percentual de confiança e uma justificativa textual.
RF-09: Log de todas as análises realizadas para auditoria e retreinamento.

Dashboard Administrativo (Next.js)

RF-10: Página de login e autenticação de usuários administradores.
RF-11: Dashboard principal com métricas: total de análises, taxa de autenticidade, confiança média, etc.
RF-12: Página para upload e análise manual de itens (aciona a API).
RF-13: Página para consulta, filtro e visualização do histórico de análises.
RF-14: Página de gerenciamento do dataset (visualizar imagens coletadas, reclassificar, disparar novos scrapings).
RF-15: Página de configuração do sistema (parâmetros dos modelos, chaves de API, fontes de scraping).

API e Infraestrutura

RF-16: API RESTful documentada com Swagger/OpenAPI.
RF-17: Todos os componentes (API, Frontend, Banco, Modelos) executados em containers Docker.
RF-18: Sistema deve ser implantável em um servidor com recursos suficientes para rodar os modelos localmente.
🏗️ ARQUITETURA TÉCNICA

Stack Principal:
* Backend/IA: Python 3.11+, FastAPI, PyTorch, Transformers (Hugging Face), Ultralytics (para RT-DETR), LangChain (para orquestração do LLM opcional).
* Frontend: Next.js 14 (App Router), TypeScript, Tailwind CSS, Axios, NextAuth.js (para autenticação).
* Banco de Dados: PostgreSQL 15+ (via Docker).
* Infra/DevOps: Docker & Docker Compose, Pydantic (validação de dados).

Estrutura de Pastas do Projeto:

luxury-auth-system/
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # App FastAPI
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── endpoints/       # auth, analyze, dataset, admin
│   │   │   └── dependencies.py
│   │   ├── core/                # Configurações
│   │   ├── models/              # Modelos Pydantic (schemas)
│   │   ├── schemas/             # Modelos SQLAlchemy (ORM)
│   │   ├── services/            # Lógica de negócio
│   │   │   ├── ai_service.py    # Orquestrador RT-DETR + LLM
│   │   │   ├── scraping_service.py
│   │   │   └── auth_service.py
│   │   ├── ml/                  # Código específico de ML
│   │   │   ├── detectors/       # RT-DETR wrapper
│   │   │   ├── llm/             # Configuração e prompt do LLM local
│   │   │   └── utils/
│   │   └── scripts/             # Scripts de scraping, treinamento
├── frontend/
│   ├── Dockerfile
│   ├── next.config.js
│   ├── package.json
│   ├── src/
│   │   ├── app/                 # Next.js App Router
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx         # Dashboard Home
│   │   │   ├── api/             # API Routes (se necessário)
│   │   │   ├── analyze/
│   │   │   ├── history/
│   │   │   ├── dataset/
│   │   │   ├── admin/
│   │   │   └── auth/
│   │   ├── components/          # Componentes React reutilizáveis
│   │   ├── lib/                 # Configuração de API, auth, etc.
│   │   └── types/               # Tipos TypeScript
└── models/                      # Volume Docker para modelos baixados
    ├── rt-detr/
    └── llama-3-8b-instruct/     # Modelo LLM local

📄 PÁGINAS E COMPONENTES (Frontend)
/auth/login: Página de login com formulário. Usa NextAuth.js para gerenciar sessão.
/ (Dashboard): Página principal após login. Contém:
MetricCard: KPI's (Total análises, % Autênticas, Confiança Média).
RecentAnalysisTable: Lista das análises mais recentes.
ChartComponent: Gráfico de análises ao longo do tempo.
/analyze: Página de análise manual.
FileUploadZone: Área de drag-and-drop para múltiplas imagens.
MetadataForm: Campos para marca, modelo, código serial, etc.
AnalysisResultPanel: Exibe resultado (veredito, confiança, justificativa) após submissão.
/history: Página de histórico.
FiltersBar: Filtros por data, veredito, marca.
AnalysisHistoryTable: Tabela paginada com todas as análises. Link para detalhes.
/dataset: Página de gerenciamento do dataset.
ScrapingControl: Botões para iniciar/parar scraping e status da execução.
DatasetGallery: Grid de imagens coletadas com filtros por label/fonte.
ImageDetailModal: Modal para visualizar imagem e editar label manualmente.
/admin/settings: Página de configurações (acesso restrito).
ModelConfigSection: Caminhos para modelos, parâmetros de inferência.
APIConfigSection: Chaves para serviços externos (se houver).
ScrapingSourcesSection: CRUD para URLs fontes do scraper.
🗄️ MODELO DE DADOS (PostgreSQL - SQLAlchemy)
# app/schemas/database.py (Exemplo de definição)
from sqlalchemy import Column, Integer, String, Float, DateTime, Boolean, JSON, ForeignKey
from sqlalchemy.orm import relationship
from datetime import datetime

class AnalysisLog(Base):
    __tablename__ = "analysis_logs"
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id")) # Se houver multi-user
    timestamp = Column(DateTime, default=datetime.utcnow)
    brand = Column(String)
    model = Column(String)
    # Resultados
    visual_score = Column(Float)  # Saída do RT-DETR (0-1)
    final_verdict = Column(String)  # 'authentic', 'fake', 'inconclusive'
    confidence = Column(Float)  # Confiança final (0-1)
    llm_justification = Column(String)  # Explicação textual do LLM
    images_metadata = Column(JSON)  # Paths/URLs das imagens submetidas

class DatasetImage(Base):
    __tablename__ = "dataset_images"
    id = Column(Integer, primary_key=True, index=True)
    source_url = Column(String)
    local_path = Column(String)  # Caminho no filesystem/bucket
    brand = Column(String)
    model = Column(String)
    label = Column(String)  # 'authentic', 'fake' (ground truth)
    source_name = Column(String)  # Nome da fonte do scraping
    scraped_at = Column(DateTime, default=datetime.utcnow)
    features_json = Column(JSON, nullable=True)  # Features extraídas pelo RT-DETR para treino futuro

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True)
    hashed_password = Column(String)
    is_active = Column(Boolean, default=True)
    is_admin = Column(Boolean, default=False)

🔄 FLUXOS E INTEGRAÇÕES

Fluxo de Autenticação de um Item:

Usuário faz upload no Frontend (/analyze) → Frontend chama POST /api/analyze.
Backend salva imagens temporariamente, chama AIService.analyze_item(images, metadata).
AIService executa RTDETRDetector.extract_features(images) para obter visual_score e visual_features.
AIService monta um prompt estruturado com visual_score, visual_features e metadata para o LLMService.
LLMService carrega o modelo Llama 3 local, gera a justificativa e parseia a resposta para obter final_verdict e confidence.
Backend salva o log em AnalysisLog e retorna a resposta JSON para o Frontend.

Fluxo de Scraping:

Admin dispara scraping via Frontend (/dataset) → Frontend chama POST /api/dataset/scrape.
Backend executa o script scraping_service.py de forma assíncrona (usando Celery ou Background Tasks do FastAPI).
Scraper coleta dados, salva imagens no volume ./data/scraped_images e insere registros no DatasetImage.

Integrações:

Hugging Face Hub: Para download inicial dos modelos RT-DETR e Llama 3.
PostgreSQL: Via SQLAlchemy ORM.
Frontend <> Backend: Comunicação via REST API (JSON).
📦 TAREFAS DE DESENVOLVIMENTO (Ordenadas)

Fase 1 - Fundação (Dias 1-15)
1. [ ] Configurar Ambiente Docker: Criar docker-compose.yml com serviços: db (Postgres), backend (FastAPI), frontend (Next.js). (Simples)
2. [ ] Estrutura Backend: Configurar FastAPI, SQLAlchemy, Pydantic, estrutura de pastas. (Simples)
3. [ ] Modelo de Dados: Implementar as classes SQLAlchemy (AnalysisLog, DatasetImage, User) e criar migrações (Alembic). (Médio)
4. [ ] Script de Scraping Básico: Desenvolver scraping_service.py para uma fonte de teste, com download de imagens e inserção no DB. (Complexo)
5. [ ] Configurar Volume para Modelos: Estruturar pasta /models e script para baixar modelos iniciais. (Simples)

Fase 2 - Núcleo de IA (Dias 16-35)
6. [ ] Integrar RT-DETR: Criar rt_detr_detector.py wrapper usando Ultralytics. Deve receber imagem e retornar score/features. (Médio)
7. [ ] Configurar LLM Local: Criar llm_service.py para carregar modelo Llama 3 8B (ou similar) via transformers. Definir pipeline de texto. (Complexo)
8. [ ] Desenvolver Lógica de Orquestração: Criar ai_service.py que integra os dois modelos, formata o prompt e parseia a resposta do LLM. (Complexo)
9. [ ] Endpoint de Análise: Implementar POST /api/analyze que usa o AIService e salva o log. (Médio)
10. [ ] API de Dataset: Implementar endpoints GET /api/dataset/images e POST /api/dataset/scrape. (Médio)

Fase 3 - Interface & Integração (Dias 36-50)
11. [ ] Setup Next.js: Configurar projeto com TypeScript, Tailwind, Axios, NextAuth. Estrutura de pastas app/. (Simples)
12. [ ] Páginas de Autenticação: Implementar login e layout com proteção de rotas via NextAuth. (Médio)
13. [ ] Dashboard Home (/): Criar componentes de métricas e tabela recente, consumindo API. (Médio)
14. [ ] Página de Análise (/analyze): Implementar upload de imagens, formulário e exibição de resultados. (Médio)
15. [ ] Página de Histórico (/history): Implementar tabela com paginação e filtros. (Médio)
16. [ ] Página de Dataset (/dataset): Implementar galeria de imagens e controles de scraping. (Complexo)
17. [ ] Integração Completa: Conectar todas as páginas frontend aos endpoints backend. Testar fluxo completo. (Médio)

Fase 4 - Ajustes & Entrega (Dias 51-60)
18. [ ] Refinamento de Prompt/LLM: Ajustar prompt e parsing baseado em testes com dados reais. (Complexo)
19. [ ] Otimizações de Performance: Cache de modelos, otimização de imagens no frontend. (Médio)
20. [ ] Documentação: Comentar código, escrever README, documentar API no Swagger. (Simples)
21. [ ] Testes e Deploy: Testes finais, ajustes no docker-compose.prod.yml, preparar para deploy no servidor do cliente. (Médio)

⚠️ CONSIDERAÇÕES IMPORTANTES
Hardware: O LLM local (Llama 3 8B) requer ~16GB de RAM/VRAM. O servidor de produção deve ter GPU dedicada (NVIDIA com 16GB+ VRAM) ou CPU muito potente com RAM suficiente. Considere começar com um modelo menor (Mistral 7B) se houver limitações.
Segurança: Proteger endpoints de administração. Validar e sanitizar uploads de imagem. Usar variáveis de ambiente para senhas e chaves.
Licenças: Verificar licenças de uso comercial dos modelos (RT-DETR, Llama 3). O Llama 3 da Meta tem licença