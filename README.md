# Vionix

Vionix는 프롬프트를 통해 자신만의 음악을 만들 수 있는 AI 음악 생성 서비스입니다.

## 📖 개요

Vionix는 오픈 소스 AI 음악 생성 모델인 [YuE](https://github.com/multimodal-art-projection/YuE)를 활용하여 텍스트 프롬프트로부터 완전한 길이의 노래를 생성하는 웹 애플리케이션의 데모 버전입니다. AWS의 강력한 클라우드 인프라(ECR, Batch)와 현대적인 웹 기술 스택(Next.js, Supabase, Vercel)을 결합하여, 사용자의 아이디어를 음악으로 빠르고 쉽게 변환할 수 있는 경험을 제공하는 것을 목표로 합니다.

**GitHub Repository:** [https://github.com/SunKimBusan/Vionix.git](https://github.com/SunKimBusan/Vionix.git)

## ✨ 주요 기능

-   **프롬프트 기반 음악 생성**: 간단한 텍스트 설명으로 원하는 분위기와 스타일의 음악을 생성합니다.
-   **생성된 음악 다운로드**: 생성된 음악을 MP3 또는 다른 오디오 파일 형식으로 다운로드하여 소장할 수 있습니다.

## 🛠️ 아키텍처 및 기술 스택

Vionix는 다음과 같은 기술들을 기반으로 구축되었습니다.

-   **Frontend**: [Next.js](https://nextjs.org/)
-   **Backend & Database**: [Supabase](https://supabase.io/)
-   **Hosting**: [Vercel](https://vercel.com/)
-   **AI Model**: [YuE (Open Full-song Music Generation Foundation Model)](https://github.com/multimodal-art-projection/YuE)
-   **AI Serving Infrastructure**:
    -   [Docker](https://www.docker.com/)
    -   [Amazon ECR (Public Repository)](https://aws.amazon.com/ecr/)
    -   [AWS Batch](https://aws.amazon.com/batch/)

## 🚀 시작하기

프로젝트를 로컬 환경에서 실행하려면 다음 단계를 따르세요.

### 1. 프로젝트 클론

```bash
git clone https://github.com/SunKimBusan/Vionix.git
cd Vionix
```

### 2. 종속성 설치

```bash
npm install
# 또는
yarn install
```

### 3. 환경 변수 설정

프로젝트 루트 디렉토리에 `.env.local` 파일을 생성하고 아래 내용을 복사하여 붙여넣으세요. 이 파일은 Supabase 프로젝트와 연결하는 데 필요한 키를 담고 있습니다.

**절대로 `.env.local` 파일을 Git에 커밋하지 마세요!** 보안을 위해 `.gitignore` 파일에 `.env.local`을 추가해야 합니다.

```
NEXT_PUBLIC_SUPABASE_URL=https://gtfpupkcffbfslazzmvu.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_mmz70ipz4ZaJnfzpBIshyw_WFnGtVth
```

### 4. 개발 서버 실행

```bash
npm run dev
# 또는
yarn dev
```

이제 브라우저에서 [http://localhost:3000](http://localhost:3000)으로 접속하여 Vionix 애플리케이션을 확인할 수 있습니다.

## 📄 라이선스

본 프로젝트는 MIT 라이선스를 따릅니다.