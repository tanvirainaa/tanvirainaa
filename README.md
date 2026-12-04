<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:fbcfe8,50:f472b6,100:be185d&height=220&section=header&text=Tanvi%20Raina&fontSize=58&fontColor=ffffff&fontAlignY=42&desc=Backend%20%26%20Cloud%20Engineer&descAlignY=62&descSize=20&descColor=ffffff" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1400&color=EC4899&center=true&vCenter=true&width=620&lines=secure+REST+APIs+with+JWT+and+RBAC;serverless+pipelines+on+AWS;data+quality+and+migration+pipelines;PostgreSQL+%C2%B7+Redis+%C2%B7+Docker+%C2%B7+Node.js;learning+as+I+build" alt="Typing SVG" />
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1e1e2e?style=for-the-badge&logo=linkedin&logoColor=f472b6)](https://www.linkedin.com/in/tanvi-raina-8b2212289/)
[![GitHub](https://img.shields.io/badge/GitHub-1e1e2e?style=for-the-badge&logo=github&logoColor=f472b6)](https://github.com/tanvirainaa)
[![LeetCode](https://img.shields.io/badge/LeetCode-1e1e2e?style=for-the-badge&logo=leetcode&logoColor=f472b6)](https://leetcode.com/u/tanvirainaa/)
[![Email](https://img.shields.io/badge/Email-1e1e2e?style=for-the-badge&logo=gmail&logoColor=f472b6)](mailto:tanviraina3015@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=f472b6&height=2&section=header" width="100%" />

## About

```ts
const tanvi = {
  role:        "Backend & Cloud Engineer",
  studying:    "B.Tech CSE · SRM IST · class of 2027",
  building:    ["multi-tenant REST APIs", "serverless AWS pipelines", "data quality and migration pipelines"],
  stack:       ["Node.js", "TypeScript", "Python", "PostgreSQL", "Redis", "AWS", "Docker"],
  quality:     "Jest + Supertest, pytest, OpenAPI docs, least-privilege IAM",
  research:    "Intern @ CLAWS (Indian Army) · paper accepted at ICOSICS",
  practice:    "DSA on LeetCode (C++)",
  offline:     ["cats", "clean APIs"],
};
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=f472b6&height=2&section=header" width="100%" />

## Featured Work

| Project | What I built | Stack |
|:--|:--|:--|
| **[IAM-Style SaaS Backend](https://github.com/tanvirainaa/YOUR-IAM-REPO)**<br/>Multi-tenant auth and RBAC | Data-driven RBAC on PostgreSQL, short-lived JWTs with Redis-backed refresh tokens for revocable sessions, and a rate limiter that holds across instances. 15 Jest/Supertest tests at 74%+ coverage. | `Node.js` `TypeScript` `PostgreSQL` `Redis` `Docker` `OpenAPI` |
| **[Master Data Quality Pipeline](https://github.com/tanvirainaa/mdq-pipeline)**<br/>Legacy-to-target data migration | Cleanses and merges 6,032 customer and vendor records from two legacy systems into 5,808 golden records, lifting quality from 84% / 78% to 98.8%. Built on Olist geography with 2,047 injected defects as an answer key: 100% detected, 57.5% auto-fixed, 4 escaped. 31 rules, fuzzy dedupe, steward exception queue, and a reconciled load with 0 mismatches. | `Python` `pandas` `PostgreSQL` `Docker` `Excel` `Streamlit` `pytest` |
| **[HireUp](https://github.com/tanvirainaa/YOUR-HIREUP-REPO)**<br/>AI career intelligence platform | Full-stack ATS resume analyzer: Node.js REST API, JWT and Google OAuth, OpenAI scoring (under 5 s in testing), validated uploads to S3. Team of 3. | `Next.js` `TypeScript` `PostgreSQL` `OpenAI API` `AWS S3` |
| **[Medilens](https://github.com/tanvirainaa/medilens-aws-project)**<br/>Serverless report analyzer | Serverless AWS pipeline that ingests PDF reports into DynamoDB behind API Gateway, with least-privilege IAM per Lambda and SNS notifications, inside the Free Tier. | `Lambda` `S3` `DynamoDB` `API Gateway` `SNS` `Python` |
| **[WhistleChain](https://github.com/tanvirainaa/whistlechain)**<br/>Decentralized whistleblower platform | Evidence encrypted in the browser with AES-256-GCM, stored on IPFS, with SHA-256 integrity hashes on-chain. Paper accepted at ICOSICS. | `Solidity` `Hardhat` `Ethers.js` `IPFS` `React` |

Also built: [S.A.R.A.](https://github.com/tanvirainaa/S.A.R.A.), an LLaMA-3.3 campus chatbot that cut query resolution time by about 60%, and [Genesis](https://github.com/tanvirainaa/genesis-pro), a CNN-based skin wellness app.

### How the IAM backend fits together

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#fce7f3','primaryBorderColor':'#ec4899','primaryTextColor':'#1f2937','lineColor':'#ec4899','secondaryColor':'#fdf2f8','tertiaryColor':'#ffffff'}}}%%
flowchart LR
    C([Client]) -->|login / API calls| A[REST API<br/>Node.js + TypeScript]
    A -->|JWT access token<br/>short-lived| C
    A --> M[RBAC middleware]
    M -->|permission lookups| R[(Redis<br/>refresh tokens · permission cache · rate limiter)]
    M -->|tenants · users · roles · permissions| P[(PostgreSQL)]
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=f472b6&height=2&section=header" width="100%" />

## Tech Stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-1e1e2e?style=flat-square&logo=python&logoColor=f472b6) ![TypeScript](https://img.shields.io/badge/TypeScript-1e1e2e?style=flat-square&logo=typescript&logoColor=f472b6) ![JavaScript](https://img.shields.io/badge/JavaScript-1e1e2e?style=flat-square&logo=javascript&logoColor=f472b6) ![C++](https://img.shields.io/badge/C++-1e1e2e?style=flat-square&logo=cplusplus&logoColor=f472b6) ![SQL](https://img.shields.io/badge/SQL-1e1e2e?style=flat-square&logo=postgresql&logoColor=f472b6) |
| **Backend and APIs** | ![Node.js](https://img.shields.io/badge/Node.js-1e1e2e?style=flat-square&logo=nodedotjs&logoColor=f472b6) ![FastAPI](https://img.shields.io/badge/FastAPI-1e1e2e?style=flat-square&logo=fastapi&logoColor=f472b6) ![Flask](https://img.shields.io/badge/Flask-1e1e2e?style=flat-square&logo=flask&logoColor=f472b6) ![OpenAPI](https://img.shields.io/badge/OpenAPI-1e1e2e?style=flat-square&logo=swagger&logoColor=f472b6) ![JWT](https://img.shields.io/badge/JWT-1e1e2e?style=flat-square&logo=jsonwebtokens&logoColor=f472b6) ![Next.js](https://img.shields.io/badge/Next.js-1e1e2e?style=flat-square&logo=nextdotjs&logoColor=f472b6) ![React](https://img.shields.io/badge/React-1e1e2e?style=flat-square&logo=react&logoColor=f472b6) |
| **Data** | ![pandas](https://img.shields.io/badge/pandas-1e1e2e?style=flat-square&logo=pandas&logoColor=f472b6) ![Streamlit](https://img.shields.io/badge/Streamlit-1e1e2e?style=flat-square&logo=streamlit&logoColor=f472b6) ![Excel](https://img.shields.io/badge/Excel-1e1e2e?style=flat-square&logo=microsoftexcel&logoColor=f472b6) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e1e2e?style=flat-square&logo=postgresql&logoColor=f472b6) ![Redis](https://img.shields.io/badge/Redis-1e1e2e?style=flat-square&logo=redis&logoColor=f472b6) ![MySQL](https://img.shields.io/badge/MySQL-1e1e2e?style=flat-square&logo=mysql&logoColor=f472b6) ![MongoDB](https://img.shields.io/badge/MongoDB-1e1e2e?style=flat-square&logo=mongodb&logoColor=f472b6) ![DynamoDB](https://img.shields.io/badge/DynamoDB-1e1e2e?style=flat-square&logo=amazondynamodb&logoColor=f472b6) |
| **Cloud and DevOps** | ![AWS](https://img.shields.io/badge/AWS-1e1e2e?style=flat-square&logo=amazonwebservices&logoColor=f472b6) ![Docker](https://img.shields.io/badge/Docker-1e1e2e?style=flat-square&logo=docker&logoColor=f472b6) ![Kubernetes](https://img.shields.io/badge/Kubernetes-1e1e2e?style=flat-square&logo=kubernetes&logoColor=f472b6) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1e1e2e?style=flat-square&logo=githubactions&logoColor=f472b6) ![Jenkins](https://img.shields.io/badge/Jenkins-1e1e2e?style=flat-square&logo=jenkins&logoColor=f472b6) ![Linux](https://img.shields.io/badge/Linux-1e1e2e?style=flat-square&logo=linux&logoColor=f472b6) ![Git](https://img.shields.io/badge/Git-1e1e2e?style=flat-square&logo=git&logoColor=f472b6) |
| **Testing** | ![Jest](https://img.shields.io/badge/Jest-1e1e2e?style=flat-square&logo=jest&logoColor=f472b6) ![pytest](https://img.shields.io/badge/pytest-1e1e2e?style=flat-square&logo=pytest&logoColor=f472b6) ![Postman](https://img.shields.io/badge/Postman-1e1e2e?style=flat-square&logo=postman&logoColor=f472b6) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=f472b6&height=2&section=header" width="100%" />

## Activity

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=tanvirainaa&show_icons=true&hide_border=true&title_color=ec4899&icon_color=f472b6&text_color=9ca3af&bg_color=00000000" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tanvirainaa&layout=compact&hide_border=true&title_color=ec4899&text_color=9ca3af&bg_color=00000000" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=tanvirainaa&bg_color=00000000&color=f472b6&line=ec4899&point=fbcfe8&area=true&area_color=f472b6&hide_border=true" width="100%" />

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=f472b6&height=2&section=header" width="100%" />

## Education and Certification

| | | |
|:--|:--|:--|
| B.Tech, Computer Science and Engineering | SRM Institute of Science and Technology | 2023 – 2027 · CGPA 8.1/10 |
| [SAP Certified Data Analyst: SAP Analytics Cloud (C_SAC_2601)](https://www.credly.com/badges/a4b9ff71-a9ca-438a-a4b7-19198702dec4/public_url) | SAP | Apr 2026 – Apr 2027 |

<div align="center">

<br/>

ฅ^•ﻌ•^ฅ &nbsp; *i love cats*

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:fbcfe8,50:f472b6,100:be185d&height=90&section=footer" width="100%" />

</div>
