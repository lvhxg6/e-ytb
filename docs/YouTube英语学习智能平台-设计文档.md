# YouTube英语学习智能平台 - 技术设计文档

## 📋 文档信息

| 项目 | 内容 |
|------|------|
| **项目名称** | YouTube英语学习智能平台 |
| **文档版本** | v2.0 |
| **创建日期** | 2025-11-23 |
| **产品阶段** | MVP（最小可行产品） |
| **目标用户** | 英语学习者 |
| **核心价值** | 通过AI技术将YouTube英语视频拆分为结构化知识点,提供智能学习和口语练习 |

---

## 1. 项目概览

### 1.1 项目背景

**业务痛点:**
- YouTube上有大量优质英语教学视频,但学习效率低
- 视频内容缺乏结构化拆分,难以系统学习
- 缺少配套的练习题和口语评分功能
- 学习者无法针对性地学习语法、词汇、发音等知识点

**解决方案:**
- 利用AI技术(DeepSeek-V3)自动拆分视频为7个维度的知识点(主题、对话、语法、词汇、短语、句型、发音)
- 提供中文讲解和例句,降低学习门槛
- 自动生成练习题,巩固知识点
- 集成发音评分功能(Azure),提供实时反馈

### 1.2 核心功能

```mermaid
graph TB
    subgraph Admin["管理员功能"]
        direction TB
        A1[添加YouTube视频]
        A2[监控处理状态]
        A3[视频上线/下线管理]
    end

    subgraph System["系统自动处理"]
        direction TB
        B1[视频下载]
        B2[STT语音转写]
        B3[AI知识点拆分]
        B4[音频切片生成]
        B5[题目自动生成]

        B1 --> B2 --> B3 --> B4 --> B5
    end

    subgraph Learning["用户学习功能"]
        direction TB
        C1[浏览视频列表]
        C2[查看知识点详情]
        C3[做练习题]
        C4[口语跟读练习]
        C5[发音评分反馈]
        C6[学习进度跟踪]

        C1 --> C2
        C2 --> C3
        C2 --> C4
        C4 --> C5
        C3 --> C6
    end

    A1 --> B1
    B5 --> C1
```

### 1.3 用户角色

| 角色 | 权限 | 核心功能 |
|------|------|----------|
| **管理员** | 系统管理 | - 添加YouTube视频URL<br>- 监控处理进度<br>- 视频上线/下线控制<br>- 处理失败重试 |
| **学习者** | 学习功能 | - 浏览视频和知识点<br>- 完成练习题<br>- 口语跟读练习<br>- 查看学习进度 |

### 1.4 项目范围

**MVP阶段包含:**
- ✅ 视频自动处理流水线(下载→转写→AI分析→切片→题目生成)
- ✅ 7维度知识点拆分(主题、对话、语法、词汇、短语、句型、发音)
- ✅ 练习题自动生成
- ✅ 口语跟读与发音评分
- ✅ 学习进度跟踪

**MVP阶段不包含:**
- ❌ 移动端APP(仅PC Web)
- ❌ 社交功能(评论、分享)
- ❌ 个性化推荐算法
- ❌ 多语言支持(仅英语)
- ❌ 实时协作学习

---

## 2. 架构设计

### 2.1 整体架构(C4 - System Context)

```mermaid
graph TB
    subgraph ExtSys["外部系统"]
        direction TB
        YT[YouTube]
        DeepSeek[DeepSeek API]
        GLM[智谱GLM-4-Flash]
        XF[科大讯飞 STT/TTS]
        Azure[Azure 发音评分]
        OSS[阿里云OSS+CDN]
    end

    subgraph Platform["YouTube英语学习平台"]
        direction TB
        Web[Next.js前端]
        API[FastAPI后端]
        DB[(PostgreSQL)]
        Cache[(Redis)]
        Celery[Celery Worker]
    end

    subgraph Users["用户"]
        direction TB
        Admin[管理员]
        User[学习者]
    end

    Admin -->|添加视频| Web
    User -->|学习| Web

    Web -->|REST API| API
    API -->|读写| DB
    API -->|缓存| Cache
    API -->|触发任务| Celery

    Celery -->|下载视频| YT
    Celery -->|STT转写| XF
    Celery -->|知识点拆分| DeepSeek
    Celery -->|题目生成| GLM
    Celery -->|存储文件| OSS

    API -->|发音评分| Azure
    Web -->|加载资源| OSS
```

### 2.2 技术分层架构

```mermaid
graph TB
    subgraph UserLayer["用户层"]
        direction TB
        Browser[浏览器 PC Web]
    end

    subgraph FrontendLayer["前端展示层"]
        direction TB
        NextJS[Next.js 14 + React 18]
        UI[shadcn/ui + Tailwind CSS]
        Audio[wavesurfer.js 音频波形]
        Record[RecordRTC 录音]
        State[Zustand 状态管理]

        NextJS --> UI
        NextJS --> Audio
        NextJS --> Record
        NextJS --> State
    end

    subgraph BackendLayer["后端服务层"]
        direction TB
        Gateway[API Gateway FastAPI]

        subgraph BizSvc["业务服务"]
            direction TB
            UserSvc[用户服务 JWT认证]
            VideoSvc[视频服务 元数据管理]
            LearnSvc[学习服务 知识点/进度]
            SpeakSvc[口语服务 评分/录音]
        end

        Gateway --> UserSvc
        Gateway --> VideoSvc
        Gateway --> LearnSvc
        Gateway --> SpeakSvc
    end

    subgraph DataLayer["数据层"]
        direction TB
        PG[(PostgreSQL 15<br/>主数据存储)]
        Redis[(Redis 7<br/>缓存+队列)]
        OSS[阿里云OSS<br/>音视频存储]
    end

    subgraph TaskLayer["任务队列层"]
        direction TB
        Celery[Celery + Redis]

        subgraph Workers["Workers"]
            direction TB
            W1[视频下载 Worker]
            W2[STT转写 Worker]
            W3[AI分析 Worker]
            W4[音频切片 Worker]
            W5[题目生成 Worker]
        end

        Celery --> W1
        Celery --> W2
        Celery --> W3
        Celery --> W4
        Celery --> W5
    end

    subgraph ExtLayer["外部服务层"]
        direction TB
        YTDLP[yt-dlp 视频下载]
        XFSTT[科大讯飞 STT]
        DeepSeekAI[DeepSeek AI]
        GLM4[GLM-4-Flash 题目]
        AzureSTT[Azure 发音评分]
        FFmpeg[ffmpeg 音频处理]
    end

    Browser --> NextJS
    NextJS -->|REST API| Gateway
    Gateway --> PG
    Gateway --> Redis
    Gateway --> OSS
    Gateway --> Celery

    W1 --> YTDLP
    W2 --> XFSTT
    W3 --> DeepSeekAI
    W4 --> FFmpeg
    W5 --> GLM4

    SpeakSvc --> AzureSTT
```

### 2.3 模块划分

**前端模块:**
- **布局模块**: 导航栏、侧边栏、面包屑
- **视频列表模块**: 视频卡片、分页、筛选
- **知识点详情模块**: 7维度展示、音频播放、时间轴
- **练习模块**: 题目展示、答题、结果反馈
- **口语练习模块**: 音频波形、录音控制、评分可视化
- **进度统计模块**: 学习时长、完成率、成绩曲线

**后端模块:**
- **app/modules/video_manager**: 视频管理(CRUD、状态管理、任务触发)
- **app/modules/stt**: STT转写(科大讯飞客户端、转写任务)
- **app/modules/knowledge**: AI知识点拆分(DeepSeek客户端、Prompt管理)
- **app/modules/audio_processor**: 音频切片(ffmpeg封装、OSS上传)
- **app/modules/question**: 题目生成(GLM-4-Flash客户端、题目类型管理)
- **app/modules/pronunciation**: 发音评分(Azure客户端、评分记录)
- **app/modules/auth**: 用户认证(JWT Token、权限管理)
- **app/modules/progress**: 学习进度(进度跟踪、统计分析)

### 2.4 技术栈清单

| 技术类别 | 技术选型 | 版本 | 选型理由 |
|---------|---------|------|----------|
| **前端框架** | Next.js | 14 | SSR+SEO、React 18支持、App Router |
| **UI组件** | shadcn/ui | latest | 现代化、可定制、TypeScript友好 |
| **CSS框架** | Tailwind CSS | 3.x | 原子化CSS、快速开发 |
| **音频波形** | wavesurfer.js | 7.x | 音频可视化、交互丰富 |
| **录音** | RecordRTC | latest | 浏览器录音、格式转换 |
| **状态管理** | Zustand | 4.x | 轻量级、TypeScript友好 |
| **后端框架** | FastAPI | 0.109+ | 异步高性能、自动API文档 |
| **ORM** | SQLAlchemy | 2.0+ | 成熟稳定、支持异步 |
| **任务队列** | Celery | 5.3+ | 分布式任务、链式调用 |
| **数据库** | PostgreSQL | 15 | JSONB支持、事务强一致性 |
| **缓存** | Redis | 7 | 高性能、丰富数据结构 |
| **视频下载** | yt-dlp | latest | YouTube下载、格式转换 |
| **音频处理** | ffmpeg | 6.x | 音频切片、格式转换 |
| **STT转写** | 科大讯飞语音转写 | - | 长音频支持、单词级时间戳 |
| **TTS合成** | 科大讯飞在线语音合成 | - | 500次/天免费、100+音色 |
| **知识点AI** | DeepSeek-V3 | latest | 成本极低$0.01/视频、质量优秀 |
| **题目生成** | GLM-4-Flash | latest | 完全免费、速度快 |
| **发音评分** | Azure Pronunciation | latest | 4维度评分、音素级反馈 |
| **文件存储** | 阿里云OSS + CDN | - | 国内访问快、CDN加速 |
| **容器化** | Docker Compose | latest | 简化部署、易于扩展 |

### 2.5 关键技术决策(ADR)

**ADR-001: AI服务选择DeepSeek-V3**
- **决策**: 直接使用DeepSeek-V3进行知识点拆分
- **理由**: 成本极低($0.01/视频)、质量优秀、性能稳定、支持长文本输入
- **成本优势**: 相比Claude节省96%,相比GPT-4节省99%

**ADR-002: STT选择科大讯飞而非AssemblyAI**
- **决策**: 使用科大讯飞语音转写API
- **理由**: 国内直连速度快、支持长音频(5小时)、单词级时间戳、成本低
- **备选方案**: 百度ASR、火山引擎ASR

**ADR-003: TTS选择科大讯飞免费版**
- **决策**: 使用科大讯飞在线语音合成(500次/天免费额度)
- **理由**: 完全免费、100+音色、质量足够
- **成本节省**: 从Azure $16/1M字符降至$0,节省100%

**ADR-004: 题目生成选择GLM-4-Flash**
- **决策**: 使用智谱GLM-4-Flash生成练习题
- **理由**: 完全免费、速度快、简单任务质量足够
- **成本节省**: 从GPT-4o-mini降至$0,节省100%

**ADR-005: 采用异步任务链处理视频**
- **决策**: 使用Celery Chain串联5个任务(下载→转写→AI分析→切片→题目)
- **理由**: 每个任务耗时长(10-30分钟),需要异步处理,失败可重试单个任务
- **替代方案**: 同步处理(不可行,超时)、消息队列(过度设计)

---

## 3. 数据设计

### 3.1 数据库选型

| 数据库 | 用途 | 理由 |
|--------|------|------|
| **PostgreSQL 15** | 主数据存储 | - JSONB支持灵活存储知识点元数据<br>- 事务强一致性<br>- 成熟稳定 |
| **Redis 7** | 缓存 + 队列 | - 视频详情、知识点列表缓存<br>- Celery消息队列<br>- 分布式锁 |

### 3.2 数据库ER图

```mermaid
erDiagram
    USERS ||--o{ USER_PROGRESS : tracks
    USERS ||--o{ PRACTICE_RECORDS : submits
    USERS ||--o{ PRONUNCIATION_RECORDS : practices

    VIDEOS ||--|| TRANSCRIPTS : has
    VIDEOS ||--o{ KNOWLEDGE_POINTS : contains
    KNOWLEDGE_POINTS ||--o{ PRACTICE_QUESTIONS : generates
    KNOWLEDGE_POINTS ||--o{ USER_PROGRESS : learns
    PRACTICE_QUESTIONS ||--o{ PRACTICE_RECORDS : answers
    KNOWLEDGE_POINTS ||--o{ PRONUNCIATION_RECORDS : practices

    USERS {
        bigint id PK
        string username UK
        string email UK
        string password_hash
        string role
        timestamp created_at
        timestamp updated_at
    }

    VIDEOS {
        bigint id PK
        string video_url UK
        string video_id
        string title
        text description
        int duration
        string thumbnail_url
        string video_file_url
        string audio_file_url
        string status
        json process_log
        timestamp created_at
        timestamp updated_at
    }

    TRANSCRIPTS {
        bigint id PK
        bigint video_id FK
        text full_text
        json sentences
        json words
        string provider
        float accuracy_score
        timestamp created_at
    }

    KNOWLEDGE_POINTS {
        bigint id PK
        bigint video_id FK
        string category
        string name
        string name_cn
        text description_cn
        text content_text
        float start_time
        float end_time
        string audio_clip_url
        json examples
        json metadata
        int difficulty
        int order_index
        string ai_provider
        timestamp created_at
    }

    PRACTICE_QUESTIONS {
        bigint id PK
        bigint knowledge_point_id FK
        string question_type
        text question_text
        json options
        json correct_answer
        text explanation_cn
        int difficulty
        int order_index
        timestamp created_at
    }

    USER_PROGRESS {
        bigint id PK
        bigint user_id FK
        bigint knowledge_point_id FK
        boolean is_learned
        int practice_count
        int correct_count
        int total_study_seconds
        timestamp last_study_at
        timestamp created_at
        timestamp updated_at
    }

    PRACTICE_RECORDS {
        bigint id PK
        bigint user_id FK
        bigint question_id FK
        json user_answer
        boolean is_correct
        int time_spent_seconds
        timestamp created_at
    }

    PRONUNCIATION_RECORDS {
        bigint id PK
        bigint user_id FK
        bigint knowledge_point_id FK
        string audio_file_url
        float accuracy_score
        float fluency_score
        float prosody_score
        float completeness_score
        json word_scores
        text feedback
        timestamp created_at
    }
```

### 3.3 核心表结构设计

#### 3.3.1 videos表(视频元数据)

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | BIGINT | PK | 主键 |
| video_url | VARCHAR(500) | UK, NOT NULL | YouTube视频URL |
| video_id | VARCHAR(100) | NOT NULL | YouTube video ID |
| title | VARCHAR(500) | | 视频标题 |
| description | TEXT | | 视频描述 |
| duration | INT | | 时长(秒) |
| thumbnail_url | VARCHAR(500) | | 缩略图URL |
| video_file_url | VARCHAR(500) | | OSS视频URL |
| audio_file_url | VARCHAR(500) | | OSS音频URL |
| **status** | VARCHAR(20) | DEFAULT 'pending' | **状态**: pending/downloading/transcribing/analyzing/generating_clips/generating_questions/completed/failed |
| process_log | JSON | | 处理日志 |
| created_at | TIMESTAMP | DEFAULT NOW() | 创建时间 |
| updated_at | TIMESTAMP | DEFAULT NOW() | 更新时间 |

**索引:**
- `idx_video_url` ON (video_url)
- `idx_status` ON (status)

#### 3.3.2 transcripts表(转写结果)

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | BIGINT | PK | 主键 |
| video_id | BIGINT | FK, NOT NULL | 关联videos.id |
| full_text | TEXT | NOT NULL | 完整转写文本 |
| **sentences** | JSON | | **句子级**: [{"text": "...", "start_time": 0.0, "end_time": 5.2, "words": [...]}] |
| **words** | JSON | | **单词级**: [{"text": "Hello", "start_time": 0.0, "end_time": 0.5}] |
| provider | VARCHAR(50) | DEFAULT 'xunfei' | STT提供商 |
| accuracy_score | FLOAT | | 识别准确度 |
| created_at | TIMESTAMP | DEFAULT NOW() | 创建时间 |

**索引:**
- `idx_video_id` ON (video_id)

#### 3.3.3 knowledge_points表(知识点)

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | BIGINT | PK | 主键 |
| video_id | BIGINT | FK, NOT NULL | 关联videos.id |
| **category** | VARCHAR(50) | NOT NULL | **分类**: topic/dialogue/grammar/vocabulary/phrase/sentence_pattern/pronunciation |
| name | VARCHAR(500) | NOT NULL | 英文名称 |
| name_cn | VARCHAR(500) | | 中文名称 |
| description_cn | TEXT | | 中文讲解 |
| content_text | TEXT | | 原文本 |
| start_time | FLOAT | | 开始时间(秒) |
| end_time | FLOAT | | 结束时间(秒) |
| audio_clip_url | VARCHAR(500) | | 音频片段URL |
| **examples** | JSON | | **例句**: [{"english": "...", "chinese": "..."}] |
| **metadata** | JSON | | **扩展信息**: {"phonetic": "...", "part_of_speech": "...", "formality": "..."} |
| difficulty | INT | DEFAULT 3 | 难度(1-5) |
| order_index | INT | | 排序索引 |
| ai_provider | VARCHAR(50) | | AI提供商(claude/deepseek) |
| created_at | TIMESTAMP | DEFAULT NOW() | 创建时间 |

**索引:**
- `idx_video_category` ON (video_id, category)
- `idx_difficulty` ON (difficulty)

#### 3.3.4 practice_questions表(练习题)

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | BIGINT | PK | 主键 |
| knowledge_point_id | BIGINT | FK, NOT NULL | 关联knowledge_points.id |
| **question_type** | VARCHAR(50) | NOT NULL | **题型**: single_choice/multiple_choice/fill_blank/true_false |
| question_text | TEXT | NOT NULL | 题目文本 |
| **options** | JSON | | **选项**: {"A": "...", "B": "...", "C": "...", "D": "..."} |
| **correct_answer** | JSON | | **正确答案**: "A" 或 ["A", "C"] |
| explanation_cn | TEXT | | 中文解析 |
| difficulty | INT | DEFAULT 3 | 难度(1-5) |
| order_index | INT | | 排序索引 |
| created_at | TIMESTAMP | DEFAULT NOW() | 创建时间 |

**索引:**
- `idx_kp_id` ON (knowledge_point_id)

#### 3.3.5 pronunciation_records表(发音记录)

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | BIGINT | PK | 主键 |
| user_id | BIGINT | FK, NOT NULL | 关联users.id |
| knowledge_point_id | BIGINT | FK, NOT NULL | 关联knowledge_points.id |
| audio_file_url | VARCHAR(500) | | 录音文件URL |
| **accuracy_score** | FLOAT | | **准确度评分**(0-100) |
| **fluency_score** | FLOAT | | **流利度评分**(0-100) |
| **prosody_score** | FLOAT | | **韵律评分**(0-100) |
| **completeness_score** | FLOAT | | **完整度评分**(0-100) |
| **word_scores** | JSON | | **单词级评分**: [{"word": "Hello", "accuracy": 95, "error_type": "None"}] |
| feedback | TEXT | | 反馈建议 |
| created_at | TIMESTAMP | DEFAULT NOW() | 创建时间 |

**索引:**
- `idx_user_kp` ON (user_id, knowledge_point_id)

### 3.4 缓存设计

**Redis缓存策略:**

| 缓存KEY | 类型 | 过期时间 | 说明 |
|---------|------|----------|------|
| `video:detail:{id}` | String | 1小时 | 视频详情(包含知识点统计) |
| `video:list:{page}:{status}` | String | 10分钟 | 视频列表(分页) |
| `kp:detail:{id}` | String | 1小时 | 知识点详情(包含例句、题目数量) |
| `kp:list:{video_id}:{category}` | List | 30分钟 | 知识点列表(按视频和类别) |
| `user:progress:{user_id}` | Hash | 10分钟 | 用户学习进度汇总 |
| `celery:task:{task_id}` | String | 24小时 | Celery任务状态 |

**缓存失效策略:**
- 写穿(Write-Through): 更新数据库时同步更新缓存
- 惰性失效(Lazy Expiration): 读取时检查是否过期,过期则重新加载
- 主动失效: 视频处理完成后清除相关缓存

### 3.5 数据流图

```mermaid
flowchart LR
    subgraph Input["数据输入"]
        direction TB
        Admin[管理员输入<br/>YouTube URL]
        User[用户操作<br/>学习/练习]
    end

    subgraph Process["数据处理"]
        direction TB
        API[FastAPI]
        Celery[Celery Workers]

        API -->|触发任务| Celery
        Celery -->|更新状态| API
    end

    subgraph Storage["数据存储"]
        PG[(PostgreSQL<br/>持久化存储)]
        Redis[(Redis<br/>缓存+队列)]
        OSS[阿里云OSS<br/>音视频文件]
    end

    subgraph Output["数据输出"]
        direction TB
        Web[前端展示]
        CDN[CDN加速]
    end

    Admin --> API
    User --> Web
    Web -->|REST API| API

    API --> PG
    API --> Redis
    Celery --> PG
    Celery --> OSS

    PG -->|查询| API
    Redis -->|读取| API
    OSS -->|CDN| Web

    API --> Web
```

---

## 4. 核心流程设计

### 4.1 视频处理流水线(核心业务流程)

```mermaid
flowchart TD
    Start([管理员添加YouTube URL]) --> CreateRecord[创建videos记录<br/>status=pending]
    CreateRecord --> TriggerPipeline[触发Celery任务链]

    TriggerPipeline --> Task1[Task 1: 下载视频<br/>yt-dlp]

    Task1 -->|更新status=downloading| DownloadVideo[下载视频+音频]
    DownloadVideo --> ExtractAudio[ffmpeg提取音频<br/>16kHz单声道]
    ExtractAudio --> UploadOSS1[上传OSS:<br/>/videos/id.mp4<br/>/audios/id.mp3]
    UploadOSS1 --> UpdateDB1[更新videos表:<br/>video_file_url<br/>audio_file_url]

    UpdateDB1 --> Task2[Task 2: STT转写<br/>科大讯飞]

    Task2 -->|更新status=transcribing| PrepareSTT[调用讯飞API:<br/>prepare→upload→merge]
    PrepareSTT --> PollResult[轮询获取结果<br/>最多等待30分钟]
    PollResult --> ParseTranscript[解析转写结果:<br/>full_text, sentences, words]
    ParseTranscript --> SaveTranscript[保存transcripts表]

    SaveTranscript --> Task3[Task 3: AI知识点拆分<br/>DeepSeek-V3]

    Task3 -->|更新status=analyzing| FormatPrompt[格式化Prompt:<br/>title+description+transcript]
    FormatPrompt --> CallDeepSeek[调用DeepSeek API]
    CallDeepSeek --> ParseAI[解析AI返回JSON:<br/>7维度知识点]

    ParseAI --> SaveKP[保存knowledge_points表<br/>约50-100条记录]

    SaveKP --> Task4[Task 4: 音频切片<br/>ffmpeg]

    Task4 -->|更新status=generating_clips| LoopKP[遍历knowledge_points]
    LoopKP --> GetTime[获取start_time, end_time]
    GetTime --> CutAudio[ffmpeg切分音频:<br/>-ss start -to end]
    CutAudio --> UploadClip[上传OSS:<br/>/clips/video_id/kp_id.mp3]
    UploadClip --> UpdateKP[更新audio_clip_url]
    UpdateKP -->|继续下一个| LoopKP
    UpdateKP -->|全部完成| Task5[Task 5: 题目生成<br/>GLM-4-Flash]

    Task5 -->|更新status=generating_questions| LoopKP2[遍历knowledge_points]
    LoopKP2 --> CallGLM[调用GLM-4-Flash:<br/>生成3-5道题]
    CallGLM --> ParseQuestions[解析题目JSON]
    ParseQuestions --> SaveQuestions[保存practice_questions表]
    SaveQuestions -->|继续下一个| LoopKP2
    SaveQuestions -->|全部完成| Complete[更新status=completed]

    Complete --> End([处理完成<br/>用户可见])

    Task1 -.->|失败| Failed[status=failed<br/>记录错误日志]
    Task2 -.->|失败| Failed
    Task3 -.->|失败| Failed
    Task4 -.->|失败| Failed
    Task5 -.->|失败| Failed

    Failed --> Retry{重试次数小于3?}
    Retry -->|是| TriggerPipeline
    Retry -->|否| End2([处理失败<br/>需人工介入])
```

### 4.2 用户学习流程(时序图)

```mermaid
sequenceDiagram
    actor User as 学习者
    participant Web as Next.js前端
    participant API as FastAPI后端
    participant Cache as Redis缓存
    participant DB as PostgreSQL
    participant CDN as OSS+CDN

    User->>Web: 1. 访问首页
    Web->>API: GET /api/videos?page=1
    API->>Cache: 检查缓存: video:list:1

    alt 缓存命中
        Cache-->>API: 返回缓存数据
    else 缓存未命中
        API->>DB: SELECT * FROM videos<br/>WHERE status='completed'
        DB-->>API: 返回视频列表
        API->>Cache: 写入缓存(10分钟)
    end

    API-->>Web: 返回视频列表<br/>(缩略图、标题、时长等)
    Web-->>User: 展示视频卡片

    User->>Web: 2. 点击视频
    Web->>API: GET /api/videos/{id}
    API->>Cache: 检查缓存: video:detail:{id}

    alt 缓存命中
        Cache-->>API: 返回缓存数据
    else 缓存未命中
        API->>DB: 联表查询:<br/>videos JOIN knowledge_points
        DB-->>API: 返回视频详情+知识点统计
        API->>Cache: 写入缓存(1小时)
    end

    API-->>Web: 返回视频详情<br/>(7维度知识点数量)
    Web-->>User: 展示视频详情页

    User->>Web: 3. 点击"词汇"维度
    Web->>API: GET /api/knowledge-points?<br/>video_id={id}&category=vocabulary
    API->>Cache: 检查缓存: kp:list:{id}:vocabulary

    alt 缓存命中
        Cache-->>API: 返回缓存数据
    else 缓存未命中
        API->>DB: SELECT * FROM knowledge_points<br/>WHERE video_id={id} AND category='vocabulary'
        DB-->>API: 返回词汇列表
        API->>Cache: 写入缓存(30分钟)
    end

    API-->>Web: 返回词汇知识点列表
    Web-->>User: 展示词汇卡片

    User->>Web: 4. 点击某个单词
    Web->>API: GET /api/knowledge-points/{kp_id}
    API->>DB: 查询knowledge_points表
    DB-->>API: 返回详情:<br/>name, name_cn, description_cn,<br/>examples, metadata, audio_clip_url
    API-->>Web: 返回知识点详情

    Web->>CDN: 加载音频: audio_clip_url
    CDN-->>Web: 返回音频流
    Web-->>User: 展示知识点详情<br/>+ 播放音频

    User->>Web: 5. 点击"做练习"按钮
    Web->>API: GET /api/practice/questions?<br/>kp_id={kp_id}
    API->>DB: SELECT * FROM practice_questions<br/>WHERE knowledge_point_id={kp_id}
    DB-->>API: 返回3-5道题
    API-->>Web: 返回题目列表
    Web-->>User: 展示题目(单选/多选/填空等)

    User->>Web: 6. 提交答案
    Web->>API: POST /api/practice/submit<br/>{ question_id, user_answer }
    API->>DB: 1. 查询正确答案
    DB-->>API: 返回correct_answer
    API->>API: 2. 判断正误

    API->>DB: 3. 插入practice_records
    API->>DB: 4. 更新user_progress:<br/>practice_count++,<br/>correct_count+=(is_correct?1:0)

    API-->>Web: 返回结果:<br/>{ is_correct, explanation_cn }
    Web-->>User: 显示正误+解析

    User->>Web: 7. 记录学习时长
    Web->>API: POST /api/progress/study<br/>{ kp_id, study_seconds }
    API->>DB: UPDATE user_progress<br/>SET total_study_seconds+=...,<br/>last_study_at=NOW(),<br/>is_learned=TRUE
    API-->>Web: 返回成功
```

### 4.3 口语练习流程(时序图)

```mermaid
sequenceDiagram
    actor User as 学习者
    participant Web as 前端(RecordRTC)
    participant API as FastAPI后端
    participant Azure as Azure 发音评分API
    participant DB as PostgreSQL
    participant OSS as 阿里云OSS

    User->>Web: 1. 进入口语练习页
    Web->>Web: 播放原音(audio_clip_url)
    Web-->>User: 听原音

    User->>Web: 2. 点击"开始录音"
    Web->>Web: RecordRTC.startRecording()
    Web-->>User: 录音中(显示波形)

    User->>Web: 3. 点击"停止录音"
    Web->>Web: RecordRTC.stopRecording()
    Web->>Web: 生成audioBlob(webm格式)
    Web-->>User: 可试听录音

    User->>Web: 4. 点击"提交评分"
    Web->>API: POST /api/pronunciation/score<br/>FormData: { audio_file, reference_text, kp_id }

    API->>API: 1. 转换格式:<br/>webm → wav (16kHz, 单声道)
    API->>OSS: 2. 上传录音文件
    OSS-->>API: 返回audio_file_url

    API->>Azure: 3. 调用Azure API:<br/>pronunciation assessment
    Note over API,Azure: 请求参数:<br/>- audio: wav文件流<br/>- referenceText: 原文<br/>- language: en-US

    Azure->>Azure: 4. 分析发音:<br/>- 整体准确度<br/>- 流利度<br/>- 韵律<br/>- 单词级评分

    Azure-->>API: 5. 返回评分结果:<br/>{ AccuracyScore, FluencyScore,<br/>ProsodicScore, CompletenessScore,<br/>Words: [{ Word, AccuracyScore,<br/>ErrorType }] }

    API->>DB: 6. 保存pronunciation_records:<br/>user_id, kp_id, audio_file_url,<br/>accuracy_score, fluency_score,<br/>prosody_score, completeness_score,<br/>word_scores

    API->>DB: 7. 更新user_progress:<br/>口语练习次数++

    API-->>Web: 8. 返回评分结果

    Web->>Web: 9. 可视化展示:<br/>- 整体评分(圆形进度条)<br/>- 4维度雷达图<br/>- 单词级高亮(红色=错误,黄色=一般,绿色=优秀)

    Web-->>User: 显示评分+反馈建议
```

### 4.4 Celery任务链调用关系

```mermaid
graph LR
    Trigger[API触发:<br/>process_video_pipeline.delay video_id]

    Trigger --> T1[Task 1<br/>download_video_task]
    T1 -->|输出: video_id, audio_url| T2[Task 2<br/>transcribe_audio_task]
    T2 -->|输出: video_id, transcript| T3[Task 3<br/>analyze_content_task]
    T3 -->|输出: video_id| T4[Task 4<br/>generate_audio_clips_task]
    T4 -->|输出: video_id| T5[Task 5<br/>generate_questions_task]
    T5 --> Complete[任务链完成]

    T1 -.->|失败| Retry1[重试3次<br/>间隔60秒]
    T2 -.->|失败| Retry2[重试2次<br/>间隔120秒]
    T3 -.->|失败| Retry3[重试2次<br/>间隔30秒]
    T4 -.->|失败| Retry4[重试2次<br/>间隔60秒]
    T5 -.->|失败| Retry5[重试2次<br/>间隔60秒]

    Retry1 -.->|仍失败| Failed[status=failed]
    Retry2 -.->|仍失败| Failed
    Retry3 -.->|仍失败| Failed
    Retry4 -.->|仍失败| Failed
    Retry5 -.->|仍失败| Failed
```

---

## 5. 接口设计

### 5.1 RESTful API规范

**基本规范:**
- **协议**: HTTPS
- **Base URL**: `https://api.example.com/api/v1`
- **请求格式**: `application/json`
- **响应格式**: `application/json`
- **认证方式**: JWT Bearer Token
- **分页参数**: `page`(页码,从1开始)、`page_size`(每页数量,默认20,最大100)
- **排序参数**: `sort`(字段名)、`order`(asc/desc)
- **筛选参数**: 直接使用查询参数,如`status=completed`

**统一响应格式:**

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

**错误响应格式:**

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VIDEO_NOT_FOUND",
    "message": "视频不存在",
    "details": null
  }
}
```

### 5.2 核心接口清单

#### 5.2.1 认证接口

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/auth/register` | POST | 用户注册 | 否 |
| `/auth/login` | POST | 用户登录(返回JWT Token) | 否 |
| `/auth/refresh` | POST | 刷新Token | 是 |
| `/auth/me` | GET | 获取当前用户信息 | 是 |

**示例: 用户登录**

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```

**响应:**

```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer",
    "expires_in": 86400,
    "user": {
      "id": 1,
      "username": "user@example.com",
      "role": "learner"
    }
  }
}
```

#### 5.2.2 视频管理接口(管理员)

| 接口 | 方法 | 说明 | 认证 | 权限 |
|------|------|------|------|------|
| `/admin/videos` | POST | 添加视频(触发处理任务) | 是 | admin |
| `/admin/videos` | GET | 获取视频列表(分页) | 是 | admin |
| `/admin/videos/{id}` | GET | 获取视频详情 | 是 | admin |
| `/admin/videos/{id}/status` | GET | 获取处理状态和进度 | 是 | admin |
| `/admin/videos/{id}/retry` | PUT | 重试失败的视频 | 是 | admin |

**示例: 添加视频**

```http
POST /api/v1/admin/videos
Authorization: Bearer {token}
Content-Type: application/json

{
  "video_url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
}
```

**响应:**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "video_url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "video_id": "dQw4w9WgXcQ",
    "status": "pending",
    "created_at": "2025-11-23T10:00:00Z"
  }
}
```

#### 5.2.3 视频浏览接口(用户)

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/videos` | GET | 获取视频列表(仅completed) | 否 |
| `/videos/{id}` | GET | 获取视频详情(含知识点统计) | 否 |
| `/videos/{id}/transcript` | GET | 获取转写文本 | 是 |

#### 5.2.4 知识点接口

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/knowledge-points` | GET | 获取知识点列表(按video_id+category筛选) | 否 |
| `/knowledge-points/{id}` | GET | 获取知识点详情(含例句、音频) | 否 |
| `/knowledge-points/{id}/questions` | GET | 获取该知识点的练习题 | 是 |

**示例: 获取知识点列表**

```http
GET /api/v1/knowledge-points?video_id=1&category=vocabulary&page=1&page_size=20
```

**响应:**

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "category": "vocabulary",
      "name": "procrastination",
      "name_cn": "拖延",
      "difficulty": 3,
      "audio_clip_url": "https://cdn.example.com/clips/1/1.mp3",
      "start_time": 12.5,
      "end_time": 18.3
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 45,
    "total_pages": 3
  }
}
```

#### 5.2.5 练习接口

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/practice/questions` | GET | 获取题目列表(按kp_id) | 是 |
| `/practice/submit` | POST | 提交答案 | 是 |
| `/practice/records` | GET | 获取练习记录 | 是 |

**示例: 提交答案**

```http
POST /api/v1/practice/submit
Authorization: Bearer {token}
Content-Type: application/json

{
  "question_id": 10,
  "user_answer": "A"
}
```

**响应:**

```json
{
  "success": true,
  "data": {
    "is_correct": true,
    "correct_answer": "A",
    "explanation_cn": "procrastination是名词,表示拖延症,常用搭配是overcome procrastination(克服拖延症)。",
    "time_spent_seconds": 15
  }
}
```

#### 5.2.6 发音评分接口

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/pronunciation/score` | POST | 提交录音并评分 | 是 |
| `/pronunciation/records` | GET | 获取发音记录 | 是 |

**示例: 提交录音**

```http
POST /api/v1/pronunciation/score
Authorization: Bearer {token}
Content-Type: multipart/form-data

{
  "audio_file": <binary>,
  "reference_text": "How to overcome procrastination",
  "knowledge_point_id": 1
}
```

**响应:**

```json
{
  "success": true,
  "data": {
    "id": 100,
    "accuracy_score": 85.5,
    "fluency_score": 78.0,
    "prosody_score": 82.3,
    "completeness_score": 100.0,
    "word_scores": [
      { "word": "How", "accuracy": 95, "error_type": "None" },
      { "word": "to", "accuracy": 88, "error_type": "None" },
      { "word": "overcome", "accuracy": 72, "error_type": "Mispronunciation" },
      { "word": "procrastination", "accuracy": 85, "error_type": "None" }
    ],
    "feedback": "整体表现不错!建议加强'overcome'的发音练习。",
    "audio_file_url": "https://oss.example.com/recordings/100.wav"
  }
}
```

#### 5.2.7 学习进度接口

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/progress/study` | POST | 记录学习进度 | 是 |
| `/progress/stats` | GET | 获取学习统计(总时长、完成率等) | 是 |
| `/progress/knowledge-points` | GET | 获取已学习的知识点列表 | 是 |

### 5.3 认证与鉴权

```mermaid
sequenceDiagram
    actor User
    participant Web as 前端
    participant API as API Gateway
    participant AuthSvc as 认证服务
    participant DB as PostgreSQL

    User->>Web: 1. 输入用户名密码
    Web->>API: POST /auth/login
    API->>AuthSvc: 验证凭证
    AuthSvc->>DB: SELECT * FROM users<br/>WHERE username=...
    DB-->>AuthSvc: 返回用户信息
    AuthSvc->>AuthSvc: bcrypt验证密码

    alt 验证成功
        AuthSvc->>AuthSvc: 生成JWT Token<br/>payload: {user_id, role, exp}
        AuthSvc-->>API: 返回Token
        API-->>Web: { access_token, user }
        Web->>Web: 存储Token到localStorage
        Web-->>User: 登录成功
    else 验证失败
        AuthSvc-->>API: 401 Unauthorized
        API-->>Web: 错误信息
        Web-->>User: 用户名或密码错误
    end

    User->>Web: 2. 访问受保护资源
    Web->>API: GET /api/xxx<br/>Authorization: Bearer {token}
    API->>AuthSvc: 验证Token
    AuthSvc->>AuthSvc: JWT解码+验证签名
    AuthSvc->>AuthSvc: 检查过期时间

    alt Token有效
        AuthSvc-->>API: 返回user_id, role
        API->>API: 检查权限(RBAC)

        alt 权限通过
            API->>DB: 执行业务逻辑
            DB-->>API: 返回数据
            API-->>Web: 200 OK + 数据
        else 权限不足
            API-->>Web: 403 Forbidden
        end
    else Token无效
        AuthSvc-->>API: 401 Unauthorized
        API-->>Web: Token无效,请重新登录
        Web->>Web: 清除Token
        Web-->>User: 跳转登录页
    end
```

**JWT Token结构:**

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "user_id": 1,
    "username": "user@example.com",
    "role": "learner",
    "iat": 1700000000,
    "exp": 1700086400
  },
  "signature": "..."
}
```

**权限模型(RBAC):**

| 角色 | 权限 |
|------|------|
| **admin** | - 所有管理员接口(`/admin/*`)<br>- 所有用户接口 |
| **learner** | - 所有学习接口(`/videos/*`, `/knowledge-points/*`, `/practice/*`, `/pronunciation/*`, `/progress/*`)<br>- 不能访问管理员接口 |

### 5.4 错误码规范

| HTTP状态码 | 错误码 | 说明 |
|-----------|--------|------|
| 400 | `INVALID_PARAMETER` | 参数验证失败 |
| 400 | `VIDEO_ALREADY_EXISTS` | 视频已存在 |
| 400 | `INVALID_YOUTUBE_URL` | 无效的YouTube URL |
| 401 | `UNAUTHORIZED` | 未认证(Token缺失/无效) |
| 401 | `INVALID_CREDENTIALS` | 用户名或密码错误 |
| 403 | `FORBIDDEN` | 权限不足 |
| 404 | `VIDEO_NOT_FOUND` | 视频不存在 |
| 404 | `KNOWLEDGE_POINT_NOT_FOUND` | 知识点不存在 |
| 404 | `QUESTION_NOT_FOUND` | 题目不存在 |
| 409 | `VIDEO_PROCESSING` | 视频正在处理中,无法操作 |
| 500 | `INTERNAL_SERVER_ERROR` | 服务器内部错误 |
| 500 | `AI_SERVICE_ERROR` | AI服务调用失败 |
| 500 | `STT_SERVICE_ERROR` | STT服务调用失败 |
| 500 | `OSS_UPLOAD_ERROR` | 文件上传失败 |

---

## 6. 部署架构

### 6.1 环境划分

| 环境 | 用途 | 配置 | 数据 |
|------|------|------|------|
| **开发环境(dev)** | 本地开发 | Docker Compose单机 | 测试数据 |
| **测试环境(test)** | 功能测试 | 阿里云ECS单机 | 脱敏生产数据 |
| **生产环境(prod)** | 正式上线 | 阿里云ECS单机(MVP) | 真实数据 |

### 6.2 部署拓扑图(Docker Compose)

```mermaid
graph TB
    subgraph ECS["阿里云ECS 2C4G"]
        direction TB

        subgraph Network["Docker Network: app-network"]
            direction TB
            Web[english-web容器<br/>Next.js:3000]
            API[english-api容器<br/>FastAPI:8000]
            Worker[english-celery-worker容器<br/>Celery并发4]
            Beat[english-celery-beat容器<br/>定时任务可选]
            Flower[english-flower容器<br/>监控:5555可选]
            DB[(english-db容器<br/>PostgreSQL:5432)]
            Redis[(english-redis容器<br/>Redis:6379)]
        end

        subgraph Volumes["数据卷"]
            PGData[pg_data卷<br/>持久化数据库]
            RedisData[redis_data卷<br/>持久化缓存]
        end

        Web -->|REST API| API
        API -->|读写| DB
        API -->|缓存+队列| Redis
        API -->|触发任务| Redis
        Worker -->|消费任务| Redis
        Worker -->|更新状态| DB
        Beat -->|定时调度| Redis
        Flower -->|监控| Redis

        DB -.->|挂载| PGData
        Redis -.->|挂载| RedisData
    end

    subgraph External["外部服务"]
        YT[YouTube]
        OSS[阿里云OSS+CDN]
        DeepSeek[DeepSeek API]
        GLM[GLM-4-Flash]
        XF[科大讯飞]
        Azure[Azure]
    end

    Internet[互联网用户] -->|HTTPS:443| Nginx
    Nginx -->|反向代理| Web

    Worker -->|下载| YT
    Worker -->|STT/TTS| XF
    Worker -->|AI分析| DeepSeek
    Worker -->|题目生成| GLM
    Worker -->|上传文件| OSS
    API -->|发音评分| Azure

    Web -->|加载资源| OSS
```

### 6.3 Docker Compose配置

```yaml
version: '3.8'

services:
  # Next.js前端
  web:
    build: ./frontend
    container_name: english-web
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:8000
      - NODE_ENV=production
    depends_on:
      - api
    networks:
      - app-network
    restart: unless-stopped

  # FastAPI后端
  api:
    build: ./backend
    container_name: english-api
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://admin:password@db:5432/english_learning
      - REDIS_URL=redis://redis:6379/0
      - CELERY_BROKER_URL=redis://redis:6379/0
      - CELERY_RESULT_BACKEND=redis://redis:6379/0
      # AI服务(从.env文件加载)
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY}
      - GLM_API_KEY=${GLM_API_KEY}
      - XUNFEI_APP_ID=${XUNFEI_APP_ID}
      - XUNFEI_API_KEY=${XUNFEI_API_KEY}
      - XUNFEI_API_SECRET=${XUNFEI_API_SECRET}
      - AZURE_SPEECH_KEY=${AZURE_SPEECH_KEY}
      - AZURE_SPEECH_REGION=${AZURE_SPEECH_REGION}
      # 阿里云OSS
      - OSS_ACCESS_KEY_ID=${OSS_ACCESS_KEY_ID}
      - OSS_ACCESS_KEY_SECRET=${OSS_ACCESS_KEY_SECRET}
      - OSS_ENDPOINT=${OSS_ENDPOINT}
      - OSS_BUCKET_NAME=${OSS_BUCKET_NAME}
      - CDN_DOMAIN=${CDN_DOMAIN}
    volumes:
      - ./backend:/app
      - /tmp:/tmp
    depends_on:
      - db
      - redis
    networks:
      - app-network
    restart: unless-stopped

  # PostgreSQL数据库
  db:
    image: postgres:15-alpine
    container_name: english-db
    environment:
      POSTGRES_DB: english_learning
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./backend/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network
    restart: unless-stopped

  # Redis
  redis:
    image: redis:7-alpine
    container_name: english-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    networks:
      - app-network
    restart: unless-stopped

  # Celery Worker
  celery_worker:
    build: ./backend
    container_name: english-celery-worker
    command: celery -A tasks.celery_app worker --loglevel=info --concurrency=4
    environment:
      - DATABASE_URL=postgresql://admin:password@db:5432/english_learning
      - REDIS_URL=redis://redis:6379/0
      - CELERY_BROKER_URL=redis://redis:6379/0
      - CELERY_RESULT_BACKEND=redis://redis:6379/0
      # 继承所有AI服务配置
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY}
      - GLM_API_KEY=${GLM_API_KEY}
      - XUNFEI_APP_ID=${XUNFEI_APP_ID}
      - XUNFEI_API_KEY=${XUNFEI_API_KEY}
      - XUNFEI_API_SECRET=${XUNFEI_API_SECRET}
      - OSS_ACCESS_KEY_ID=${OSS_ACCESS_KEY_ID}
      - OSS_ACCESS_KEY_SECRET=${OSS_ACCESS_KEY_SECRET}
    volumes:
      - ./backend:/app
      - /tmp:/tmp
    depends_on:
      - redis
      - db
    networks:
      - app-network
    restart: unless-stopped

  # Celery Beat(定时任务,可选)
  celery_beat:
    build: ./backend
    container_name: english-celery-beat
    command: celery -A tasks.celery_app beat --loglevel=info
    environment:
      - DATABASE_URL=postgresql://admin:password@db:5432/english_learning
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - redis
      - db
    networks:
      - app-network
    restart: unless-stopped

  # Flower(Celery监控,可选)
  flower:
    build: ./backend
    container_name: english-flower
    command: celery -A tasks.celery_app flower --port=5555
    ports:
      - "5555:5555"
    environment:
      - CELERY_BROKER_URL=redis://redis:6379/0
      - CELERY_RESULT_BACKEND=redis://redis:6379/0
    depends_on:
      - redis
    networks:
      - app-network
    restart: unless-stopped

volumes:
  pg_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

### 6.4 CI/CD流程

```mermaid
flowchart LR
    subgraph DevPhase["开发阶段"]
        direction TB
        Dev[开发者本地开发]
        Dev --> Commit[git commit]
        Commit --> Push[git push to main]
    end

    subgraph CIPhase["CI阶段 GitHub Actions"]
        Push --> Trigger[触发CI流程]
        Trigger --> Checkout[检出代码]
        Checkout --> Test[运行测试]

        Test -->|单元测试| UnitTest[pytest]
        Test -->|集成测试| IntTest[API测试]
        Test -->|代码质量| Lint[flake8 + black]

        UnitTest --> BuildCheck{测试通过?}
        IntTest --> BuildCheck
        Lint --> BuildCheck

        BuildCheck -->|是| Build[构建Docker镜像]
        BuildCheck -->|否| Fail[CI失败<br/>通知开发者]

        Build --> Push2Registry[推送到阿里云<br/>容器镜像服务]
    end

    subgraph CDPhase["CD阶段"]
        direction TB
        Push2Registry --> Deploy{部署到哪个环境?}

        Deploy -->|main分支| DeployProd[部署到生产环境]
        Deploy -->|test分支| DeployTest[部署到测试环境]

        DeployProd --> SSH1[SSH到ECS]
        DeployTest --> SSH2[SSH到ECS]

        SSH1 --> Pull1[docker-compose pull]
        SSH2 --> Pull2[docker-compose pull]

        Pull1 --> Stop1[docker-compose down]
        Pull2 --> Stop2[docker-compose down]

        Stop1 --> Start1[docker-compose up -d]
        Stop2 --> Start2[docker-compose up -d]

        Start1 --> HealthCheck1[健康检查]
        Start2 --> HealthCheck2[健康检查]

        HealthCheck1 -->|成功| Notify1[钉钉通知:<br/>部署成功]
        HealthCheck1 -->|失败| Rollback1[回滚到上一版本]

        HealthCheck2 -->|成功| Notify2[钉钉通知:<br/>部署成功]
        HealthCheck2 -->|失败| Rollback2[回滚到上一版本]
    end
```

**GitHub Actions配置示例:**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, test]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          cd backend
          pip install -r requirements.txt

      - name: Run tests
        run: |
          cd backend
          pytest tests/ --cov=app

      - name: Lint code
        run: |
          cd backend
          flake8 app/
          black --check app/

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/test'
    steps:
      - uses: actions/checkout@v3

      - name: Build Docker images
        run: docker-compose build

      - name: Push to Aliyun Container Registry
        run: |
          docker login --username=${{ secrets.ALIYUN_REGISTRY_USER }} \
                       --password=${{ secrets.ALIYUN_REGISTRY_PASSWORD }} \
                       registry.cn-hangzhou.aliyuncs.com
          docker-compose push

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to ECS
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.ECS_HOST }}
          username: ${{ secrets.ECS_USER }}
          key: ${{ secrets.ECS_SSH_KEY }}
          script: |
            cd /opt/english-learning
            docker-compose pull
            docker-compose down
            docker-compose up -d
            sleep 10
            curl -f http://localhost:8000/health || exit 1
```

### 6.5 容器资源配置

| 容器 | CPU | 内存 | 说明 |
|------|-----|------|------|
| **english-web** | 0.5核 | 512MB | Next.js服务 |
| **english-api** | 0.5核 | 512MB | FastAPI服务 |
| **english-celery-worker** | 1核 | 1GB | 视频处理任务(并发4) |
| **english-db** | 0.5核 | 512MB | PostgreSQL |
| **english-redis** | 0.25核 | 256MB | Redis |
| **english-celery-beat** | 0.1核 | 128MB | 定时任务(可选) |
| **english-flower** | 0.1核 | 128MB | 监控(可选) |
| **总计** | 约2.5核 | 约3GB | ECS 2C4G足够 |

---

## 7. 技术选型与关键决策

### 7.1 技术栈总览

| 技术层 | 技术选型 | 月成本 | 选型理由 |
|--------|---------|--------|----------|
| **前端框架** | Next.js 14 + React 18 | $0 | SSR+SEO、现代化开发体验 |
| **UI组件** | shadcn/ui + Tailwind CSS | $0 | 开源免费、高度可定制 |
| **后端框架** | FastAPI + Celery | $0 | 异步高性能、自动API文档 |
| **数据库** | PostgreSQL 15 + Redis 7 | $0 | Docker本地部署 |
| **LLM知识点拆分** | DeepSeek-V3 | **$1/100视频** | 成本极低,质量优秀 |
| **LLM题目生成** | 智谱GLM-4-Flash | **$0(免费)** | 完全免费,性能足够 |
| **STT转写** | 科大讯飞语音转写 | 待确认 | 国内直连,长音频支持 |
| **TTS合成** | 科大讯飞在线语音合成 | **$0(免费)** | 500次/天免费额度 |
| **发音评分** | Azure Pronunciation | $0(含STT) | 4维度评分,音素级反馈 |
| **文件存储** | 阿里云OSS + CDN | $122 | 国内访问快,CDN加速 |
| **部署** | 阿里云ECS + Docker Compose | $100 | 简化部署,易于扩展 |
| **总计** | | **约$223/月 + 讯飞STT成本** | |

### 7.2 关键技术决策(ADR)

#### ADR-001: AI服务选择DeepSeek-V3

**背景:**
- 市场上主流LLM选择: Claude 3.5 Sonnet($0.25/视频)、GPT-4($0.30/视频)、DeepSeek-V3($0.01/视频)
- 需要处理长文本(20-30分钟视频转写,约5000-8000 tokens)
- 需要输出结构化JSON,包含7个维度的知识点
- MVP阶段成本控制重要,但质量不能妥协

**决策:**
直接使用DeepSeek-V3进行知识点拆分

**理由:**
- ✅ **成本极低**: $0.01/视频,相比Claude节省96%,相比GPT-4节省97%
- ✅ **质量优秀**: DeepSeek-V3在长文本理解和结构化输出方面表现优异
- ✅ **上下文长度**: 支持64K tokens,足够处理长视频转写
- ✅ **速度快**: 平均响应时间2-5秒
- ✅ **稳定性好**: API可用性>99.9%

**成本对比(处理100个视频):**
- Claude 3.5 Sonnet: $25/月
- GPT-4: $30/月
- DeepSeek-V3: $1/月

**实现:**
- `DeepSeekClient`封装DeepSeek API调用
- 使用`deepseek-chat`模型
- 针对知识点拆分优化Prompt
- 设置temperature=0.7保证输出多样性

---

#### ADR-002: STT选择科大讯飞而非AssemblyAI

**背景:**
- AssemblyAI是海外主流STT服务,但国内访问慢
- YouTube视频音频通常20-30分钟,需长音频支持
- 需要单词级时间戳用于音频切片

**决策:**
使用科大讯飞语音转写API

**理由:**
- ✅ 国内直连速度快,无需翻墙
- ✅ 支持长音频(最长5小时)
- ✅ 提供单词级时间戳(`words: [{"w": "Hello", "bg": 0, "ed": 500}]`)
- ✅ 识别准确率>90%(英语场景)
- ✅ 成本低(预计比AssemblyAI便宜80%+)

**备选方案:**
- 百度ASR
- 火山引擎ASR

**实现:**
- `XunfeiSTTClient`封装科大讯飞API(prepare→upload→merge→poll)
- 支持轮询获取结果(最多等待30分钟)
- 解析JSON返回`full_text`、`sentences`、`words`

---

#### ADR-003: 采用异步任务链处理视频

**背景:**
- 视频处理包含5个步骤:下载→转写→AI分析→切片→题目
- 每步耗时长:下载5-10分钟、转写10-20分钟、AI分析2-5分钟
- 同步处理会导致HTTP超时,用户体验差

**决策:**
使用Celery Chain串联5个异步任务

**理由:**
- ✅ 异步处理,不阻塞HTTP请求
- ✅ 任务链自动传递结果(Task1输出 → Task2输入)
- ✅ 失败可重试单个任务,不需重跑整个流程
- ✅ 支持进度查询(`GET /admin/videos/{id}/status`)
- ✅ 分布式执行,可横向扩展Worker

**替代方案:**
- ❌ 同步处理:超时,不可行
- ❌ 消息队列(RabbitMQ):过度设计,Redis足够

**实现:**
```python
pipeline = chain(
    download_video_task.s(video_id),
    transcribe_audio_task.s(),
    analyze_content_task.s(),
    generate_audio_clips_task.s(),
    generate_questions_task.s()
)
result = pipeline.apply_async()
```

---

#### ADR-004: 前端选择Next.js而非纯React SPA

**背景:**
- 需要SEO优化,让Google收录视频内容
- 需要首屏快速加载,提升用户体验
- 需要服务端渲染(SSR)生成元数据

**决策:**
使用Next.js 14 App Router

**理由:**
- ✅ SSR+SSG支持,SEO友好
- ✅ App Router提供更好的路由和布局管理
- ✅ 自动代码分割,首屏加载快
- ✅ 内置Image优化,CDN自动适配
- ✅ React 18 Server Components支持

**替代方案:**
- ❌ 纯React SPA:SEO差,首屏慢
- ❌ Vue/Nuxt:团队React技术栈

**实现:**
- App Router结构:`app/videos/[id]/page.tsx`
- SSR获取初始数据:`async function Page({ params })`
- `next.config.js`配置OSS CDN为`images.domains`

---

#### ADR-005: 数据库选择PostgreSQL而非MySQL

**背景:**
- 知识点元数据结构复杂(examples、metadata等)
- 需要灵活存储JSON数据
- 需要事务强一致性

**决策:**
使用PostgreSQL 15

**理由:**
- ✅ JSONB支持,查询性能优于MySQL JSON
- ✅ 丰富的索引类型(GIN索引支持JSONB查询)
- ✅ 事务ACID保证强一致性
- ✅ 扩展性好(PostGIS、全文搜索等)
- ✅ 开源免费,社区活跃

**替代方案:**
- ❌ MySQL:JSON查询性能差
- ❌ MongoDB:缺少事务,数据一致性弱

**实现:**
- `knowledge_points.examples`字段使用JSONB类型
- `knowledge_points.metadata`字段使用JSONB类型
- 创建GIN索引:`CREATE INDEX idx_metadata ON knowledge_points USING GIN (metadata);`

---

### 7.3 成本优化策略

**技术选型带来的成本优势:**

**各服务成本对比:**
- **TTS**: Azure $16/1M字符 → 讯飞 $0 (**节省100%**,使用免费额度)
- **LLM知识点**: GPT-4 $0.30/视频、Claude $0.25/视频 → DeepSeek-V3 $0.01/视频 (**节省96%+**)
- **LLM题目**: GPT-4o-mini $0.05/视频 → GLM-4-Flash $0 (**节省100%**)
- **STT**: AssemblyAI $0.37/小时 → 讯飞 预计$0.07/小时 (**节省80%+**)

**月成本预估(处理100个视频):**
- DeepSeek AI: $1
- OSS存储+CDN: $122
- ECS服务器: $100
- **总计**: **约$223/月** + 讯飞STT成本

**成本优化要点:**
- 选择国产高性价比LLM服务(DeepSeek、智谱)
- 使用讯飞免费TTS额度
- 阿里云OSS+CDN国内访问优化
- 单机部署降低运维复杂度

---

## 8. 非功能需求

### 8.1 性能指标

| 指标 | 目标 | 说明 |
|------|------|------|
| **API响应时间** | P95 < 500ms | 95%的请求在500ms内响应 |
| **首屏加载时间** | < 2秒 | FCP(First Contentful Paint) |
| **视频列表加载** | < 1秒 | 20条记录分页查询 |
| **知识点详情加载** | < 300ms | Redis缓存命中率>80% |
| **音频播放延迟** | < 1秒 | CDN加速,国内访问 |
| **发音评分返回** | < 3秒 | Azure API调用 + 格式转换 |
| **并发用户** | 100人 | ECS 2C4G配置下 |
| **视频处理吞吐** | 4个/小时 | Celery Worker并发4 |

### 8.2 可用性

| 指标 | 目标 | 实现 |
|------|------|------|
| **系统可用性** | 99%(MVP阶段) | 单机部署,允许短时维护 |
| **数据持久化** | 99.99% | PostgreSQL持久化,每日备份 |
| **容器重启恢复时间** | < 30秒 | Docker Compose自动重启 |
| **任务失败重试** | 3次 | Celery自动重试机制 |

### 8.3 安全策略

#### 8.3.1 认证与授权

- **JWT Token**: HS256签名,过期时间24小时
- **密码存储**: bcrypt加密(cost=12)
- **RBAC权限**: 管理员/学习者角色隔离
- **API限流**: 100次/分钟(基于IP)

#### 8.3.2 数据安全

- **敏感信息加密**: API Key存储到环境变量,不提交到Git
- **SQL注入防护**: SQLAlchemy ORM参数化查询
- **XSS防护**: 前端输入过滤,后端输出转义
- **CSRF防护**: SameSite Cookie + CSRF Token

#### 8.3.3 网络安全

- **HTTPS**: Let's Encrypt免费证书,强制HTTPS
- **CORS**: 限制允许的Origin域名
- **Docker网络隔离**: 内部服务不暴露公网端口
- **防火墙**: 仅开放80/443/22端口

### 8.4 监控与告警

```mermaid
graph TB
    subgraph DataSource["监控数据源"]
        direction TB
        API[FastAPI Metrics]
        Celery[Celery Flower]
        PG[PostgreSQL Logs]
        Redis[Redis INFO]
        Docker[Docker Stats]
    end

    subgraph Middleware["监控中间件"]
        direction TB
        Prometheus[Prometheus<br/>指标采集]
        Loki[Loki<br/>日志聚合]
    end

    subgraph Visualization["可视化"]
        direction TB
        Grafana[Grafana Dashboard]
    end

    subgraph Alert["告警"]
        direction TB
        Rules[告警规则]
        DingTalk[钉钉机器人]
    end

    API -->|metrics endpoint| Prometheus
    Celery -->|flower API| Prometheus
    PG -->|logs| Loki
    Redis -->|redis-exporter| Prometheus
    Docker -->|cAdvisor| Prometheus

    Prometheus --> Grafana
    Loki --> Grafana

    Prometheus --> Rules
    Rules -->|触发告警| DingTalk
```

**关键监控指标:**

| 指标 | 告警阈值 | 说明 |
|------|----------|------|
| **API错误率** | > 5% | 5分钟内500错误超过5% |
| **API P95响应时间** | > 1秒 | 95分位响应时间超过1秒 |
| **Celery任务失败率** | > 10% | 任务失败率超过10% |
| **数据库连接数** | > 80 | 最大100,超过80告警 |
| **Redis内存使用** | > 80% | Redis内存使用超过80% |
| **磁盘使用率** | > 85% | ECS磁盘使用超过85% |
| **CPU使用率** | > 85% | 持续5分钟超过85% |
| **内存使用率** | > 90% | 持续5分钟超过90% |
| **AI服务调用失败** | > 20% | DeepSeek/GLM调用失败率>20% |

### 8.5 扩展性设计

**水平扩展方案(未来):**

```mermaid
graph TB
    subgraph LBLayer["负载均衡层"]
        direction TB
        LB[Nginx/ALB]
    end

    subgraph WebCluster["Web服务集群"]
        direction TB
        Web1[Next.js实例1]
        Web2[Next.js实例2]
        Web3[Next.js实例N]
    end

    subgraph APICluster["API服务集群"]
        direction TB
        API1[FastAPI实例1]
        API2[FastAPI实例2]
        API3[FastAPI实例N]
    end

    subgraph WorkerCluster["Worker集群"]
        direction TB
        W1[Celery Worker 1]
        W2[Celery Worker 2]
        W3[Celery Worker N]
    end

    subgraph DataLayer2["数据层"]
        direction TB
        PGHA[(PostgreSQL主从)]
        RedisCluster[(Redis Cluster)]
    end

    LB --> Web1
    LB --> Web2
    LB --> Web3

    Web1 --> API1
    Web2 --> API2
    Web3 --> API3

    API1 --> PGHA
    API2 --> PGHA
    API3 --> PGHA

    API1 --> RedisCluster
    API2 --> RedisCluster
    API3 --> RedisCluster

    W1 --> RedisCluster
    W2 --> RedisCluster
    W3 --> RedisCluster

    W1 --> PGHA
    W2 --> PGHA
    W3 --> PGHA
```

**扩展计划:**
- **阶段1(MVP)**: 单机Docker Compose,满足100并发
- **阶段2(用户增长)**: API+Worker横向扩展,添加Nginx负载均衡
- **阶段3(高可用)**: PostgreSQL主从复制,Redis Cluster
- **阶段4(云原生)**: 迁移到Kubernetes,实现自动弹性伸缩

---

## 附录

### A. Mermaid图示语法参考

**ER图:**
```mermaid
erDiagram
    TABLE1 ||--o{ TABLE2 : relationship
    TABLE1 {
        int id PK
        string name
        int table2_id FK
    }
    TABLE2 {
        int id PK
        string value
    }
```

**流程图:**
```mermaid
flowchart TD
    Start([开始]) --> Step1[步骤1]
    Step1 --> Decision{判断}
    Decision -->|是| Step2[步骤2]
    Decision -->|否| Step3[步骤3]
    Step2 --> End([结束])
    Step3 --> End
```

**时序图:**
```mermaid
sequenceDiagram
    participant A
    participant B
    A->>B: 请求
    B-->>A: 响应
```

### B. 环境变量配置示例

```bash
# .env文件
# 数据库
DATABASE_URL=postgresql://admin:password@db:5432/english_learning
REDIS_URL=redis://redis:6379/0

# JWT
JWT_SECRET_KEY=your-super-secret-key-change-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=1440

# AI服务
DEEPSEEK_API_KEY=sk-xxx
GLM_API_KEY=xxx
XUNFEI_APP_ID=xxx
XUNFEI_API_KEY=xxx
XUNFEI_API_SECRET=xxx
AZURE_SPEECH_KEY=xxx
AZURE_SPEECH_REGION=eastus

# 阿里云OSS
OSS_ACCESS_KEY_ID=LTAI5xxx
OSS_ACCESS_KEY_SECRET=xxx
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
OSS_BUCKET_NAME=english-learning-platform
CDN_DOMAIN=cdn.example.com

# 前端
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### C. 开发规范

**Python代码规范:**
- 遵循PEP 8
- 使用black自动格式化
- 使用flake8检查代码质量
- 类型注解使用Python 3.11+ 语法
- 文档字符串使用Google风格

**TypeScript代码规范:**
- 遵循Airbnb React规范
- 使用Prettier自动格式化
- 使用ESLint检查代码质量
- 严格模式(`strict: true`)
- 组件使用函数式组件+Hooks

**Git提交规范:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

类型:
- `feat`: 新功能
- `fix`: 修复Bug
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 重构
- `test`: 测试
- `chore`: 构建/工具链

示例:
```
feat(knowledge): 添加DeepSeek AI客户端

- 实现DeepSeekClient封装
- 支持结构化知识点提取
- 成本优化至$0.01/视频

Closes #123
```

---

**文档结束**
