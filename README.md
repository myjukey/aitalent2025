# 🧊 AI 냉장고를 부탁해

> 냉장고 속 재료로 15분 이내에 만들 수 있는 레시피를 추천해주는 AI 시스템

## 📋 프로젝트 개요

**AI 냉장고를 부탁해**는 사용자가 보유한 냉장고 재료를 입력하면, AI가 15분 이내에 조리할 수 있는 최적의 레시피를 추천해주는 지능형 요리 도우미 시스템입니다.

### 🎯 주요 기능
- **🥘 재료 기반 레시피 추천**: 냉장고 속 재료로 만들 수 있는 요리 제안
- **⏰ 15분 이내 보장**: 모든 레시피는 15분 이내 완성 가능
- **🤖 Multi-Agent 시스템**: 재료 분석 → 요리 스타일 결정 → 전문 셰프 → 가이드 제공
- **📚 RAG 기반 검색**: 한식/양식/아시아 요리 데이터베이스 활용
- **🎨 직관적 UI**: 체크박스로 간편한 재료 선택

## 🏗️ 시스템 아키텍처

```
사용자 입력 (냉장고 재료)
         ↓
   Streamlit UI (재료 선택)
         ↓
   FastAPI (/chat 엔드포인트)
         ↓
 LangGraph (Multi-Agent 워크플로우)
         ↓
    Recipe Master Agent
         ↓
 RAG 도구들 (레시피 DB 검색)
         ↓
   FAISS 벡터 검색 + GPT-4o LLM
         ↓
     15분 레시피 완성!
```

## 🔧 기술 스택

### **Backend**
- **FastAPI**: REST API 서버
- **LangChain**: AI Agent 프레임워크
- **LangGraph**: Multi-Agent 워크플로우 관리
- **Azure OpenAI**: GPT-4o 모델 활용

### **RAG System**
- **FAISS**: 벡터 데이터베이스
- **Azure OpenAI Embeddings**: 텍스트 임베딩
- **Custom Recipe Database**: 한식/양식/아시아 요리 데이터

### **Frontend**
- **Streamlit**: 웹 UI 인터페이스
- **Custom CSS**: 반응형 디자인

### **AI Agents**
- **Recipe Master**: 메인 레시피 관리자
- **Ingredient Analyzer**: 재료 분석 전문가
- **Korean Chef**: 한식 전문가
- **Western Chef**: 양식 전문가
- **Asian Chef**: 아시아 요리 전문가
- **Recipe Guide**: 요리 가이드 제공자

## 📁 프로젝트 구조

```
AI-냉장고를-부탁해/
├── README.md                    # 프로젝트 문서
├── requirements.txt             # Python 의존성
├── run.bat                      # Windows 실행 스크립트
├── run.sh                       # Linux/Mac 실행 스크립트
│
├── server/                      # Backend 서버
│   ├── main.py                  # FastAPI 메인 서버
│   ├── rag_system.py            # RAG 시스템 구현
│   ├── .env                     # 환경변수 설정
│   │
│   ├── files/                   # 레시피 데이터베이스
│   │   ├── korean_recipes.txt   # 한식 레시피 (김치볶음밥, 찌개 등)
│   │   ├── western_recipes.txt  # 양식 레시피 (파스타, 샌드위치 등)
│   │   ├── asian_recipes.txt    # 아시아 요리 (볶음면, 덮밥 등)
│   │   └── ingredients_guide.txt # 재료 가이드 (보관법, 대체재 등)
│   │
│   ├── routes/                  # API 라우터
│   │   └── chat.py              # 채팅 API (LangGraph 통합)
│   │
│   └── workflow/                # AI Workflow
│       ├── graph.py             # LangGraph 워크플로우 정의
│       ├── state.py             # 상태 관리 (메시지, 재료, 세션)
│       │
│       └── agents/              # AI Agents
│           ├── agents.py        # 6개 전문 에이전트 정의
│           ├── tools.py         # RAG 검색 도구들
│           └── utils.py         # 핸드오프 유틸리티
│
└── ui/                          # Frontend
    └── chatbot_ui.py            # Streamlit 웹 인터페이스
```

## 🚀 설치 및 실행

### **1. 환경 설정**

```bash
# 저장소 클론
git clone <repository-url>
cd AI-냉장고를-부탁해

# Python 가상환경 생성 (권장)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 또는
venv\Scripts\activate  # Windows

# 의존성 설치
pip install -r requirements.txt
```

### **2. 환경변수 설정**

`server/.env` 파일을 생성하고 Azure OpenAI API 정보를 입력하세요:

```env
# Azure OpenAI 설정
AOAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AOAI_API_KEY=your-api-key
AOAI_DEPLOY_GPT4O=your-gpt4o-deployment-name
AOAI_DEPLOY_GPT4O_MINI=your-gpt4o-mini-deployment-name
AOAI_DEPLOY_EMBED_3_LARGE=your-embedding-deployment-name
AOAI_API_VERSION=2024-10-21

# Langfuse (선택사항)
LANGFUSE_SECRET_KEY=your-secret-key
LANGFUSE_PUBLIC_KEY=your-public-key
LANGFUSE_HOST=https://cloud.langfuse.com
```

### **3. 서버 실행**

**터미널 1: FastAPI 서버**
```bash
cd server
python main.py
```
서버가 `http://localhost:8001`에서 실행됩니다.

**터미널 2: Streamlit UI**
```bash
cd ui
streamlit run chatbot_ui.py
```
웹 인터페이스가 `http://localhost:8501`에서 실행됩니다.

### **4. 자동 실행 스크립트**

**Windows:**
```bash
.\run.bat
```

**Linux/Mac:**
```bash
chmod +x run.sh
./run.sh
```

## 💡 사용 방법

### **1. 재료 선택**
- 왼쪽 사이드바에서 냉장고에 있는 재료를 체크박스로 선택
- 기타 재료는 직접 입력 가능

### **2. 레시피 요청**
- "📋 레시피 추천" 버튼 클릭
- 또는 직접 텍스트로 요청 입력

### **3. 결과 확인**
- AI가 분석한 15분 이내 완성 가능한 레시피 확인
- 조리 과정, 팁, 영양 정보 포함

### **4. 추가 기능**
- 🔄 재료 대체 방법 문의
- 💡 요리 팁 요청
- 🥗 영양 정보 확인

## 🤖 AI Agents 상세

### **Recipe Master (레시피 마스터)**
- 전체 워크플로우 관리
- 재료 분석 및 요리 스타일 결정
- RAG 도구 활용하여 레시피 검색

### **Ingredient Analyzer (재료 분석가)**
- 재료 조합 가능성 분석
- 부족한 재료 대체재 제안
- 15분 조리 시간 검증

### **요리 전문가들**
- **Korean Chef**: 김치볶음밥, 찌개, 전류 등
- **Western Chef**: 파스타, 샌드위치, 오믈렛 등
- **Asian Chef**: 볶음면, 덮밥, 카레 등

### **Recipe Guide (레시피 가이드)**
- 단계별 조리 과정 최적화
- 영양 정보 및 칼로리 계산
- 조리 팁 및 주의사항 제공

## 📊 RAG 시스템

### **데이터베이스 구성**
- **한식 레시피**: 30개 이상의 전통 한식 요리
- **양식 레시피**: 서양 요리 및 간편식
- **아시아 요리**: 일본, 중국, 태국, 베트남 요리
- **재료 가이드**: 보관법, 대체재, 영양 정보

### **검색 전략**
- FAISS 벡터 유사도 검색
- 재료 기반 맞춤형 필터링
- 조리 시간 15분 이내 보장
- LLM Fallback으로 창의적 레시피 생성

## 🧪 테스트

### **기본 기능 테스트**
```bash
# 서버 상태 확인
curl http://localhost:8001/health

# RAG 시스템 상태 확인
curl http://localhost:8001/api/v1/rag/status

# 레시피 요청 테스트
curl -X POST http://localhost:8001/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "김치, 달걀, 밥으로 레시피 추천해주세요"}'
```

### **UI 테스트**
1. `http://localhost:8501` 접속
2. 재료 선택: 김치, 달걀, 밥
3. "📋 레시피 추천" 버튼 클릭
4. 김치볶음밥 레시피 확인

## 🔍 문제 해결

### **일반적인 문제들**

**1. 포트 충돌**
```bash
# 포트 사용 확인
lsof -i :8001
lsof -i :8501

# 프로세스 종료
kill -9 <PID>
```

**2. 의존성 오류**
```bash
# 의존성 재설치
pip install --upgrade -r requirements.txt
```

**3. Azure OpenAI 연결 오류**
- `.env` 파일의 API 키와 엔드포인트 확인
- Azure 구독 및 배포 상태 확인

**4. RAG 검색 실패**
- `server/files/` 디렉토리의 레시피 파일들 존재 확인
- 파일 인코딩 UTF-8 확인

### **로그 확인**
```bash
# FastAPI 서버 로그
tail -f server/logs/app.log

# Streamlit 로그
streamlit run chatbot_ui.py --logger.level debug
```

## 📈 성능 최적화

### **응답 시간 개선**
- RAG 벡터 검색 결과 캐싱
- Agent 응답 스트리밍
- 동시 요청 처리 제한

### **메모리 사용량 최적화**
- FAISS 인덱스 메모리 매핑
- LLM 응답 배치 처리
- 세션 상태 정리

## 🛠️ 개발 환경

### **코드 스타일**
```bash
# 코드 포맷팅
black .
isort .

# 린팅
flake8 .
pylint server/ ui/
```

### **의존성 관리**
```bash
# requirements.txt 업데이트
pip freeze > requirements.txt

# 보안 취약점 검사
pip audit
```

## 📞 연락처

- **프로젝트 작성자**: 쭈도리
- **이메일**: jjoo@sk.com


**🧊 AI 냉장고를 부탁해와 함께 냉장고 속 재료로 맛있는 요리를 만들어보세요!**