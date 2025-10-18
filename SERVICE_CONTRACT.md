# Social Media Platform - Service Contract

**Version:** 1.0  
**Date:** 2025-10-18  
**Status:** Draft

---

## 1. Service Overview

### 1.1 Service Name
**ConnectHub** - A Modern Social Media Platform

### 1.2 Service Description
ConnectHub is a real-time social media platform enabling users to create posts, engage through comments, and receive instant notifications about interactions. The platform emphasizes user engagement, real-time communication, and a seamless user experience across devices.

### 1.3 Business Objectives
- Provide a reliable and scalable social media experience
- Enable real-time user interactions and notifications
- Support high concurrent user activity (target: 100K+ active users)
- Ensure data privacy and security
- Deliver sub-second response times for core operations

### 1.4 Target Audience
- General public (ages 13+)
- Content creators and influencers
- Businesses seeking social engagement
- Communities and interest groups

### 1.5 Key Features
- **User Management**: Registration, authentication, profile management
- **Posts**: Create, edit, delete, and share text/media posts
- **Comments**: Threaded commenting system with nested replies
- **Real-time Notifications**: Instant updates for likes, comments, mentions
- **Social Graph**: Follow/unfollow users, feed personalization
- **Content Discovery**: Search, trending topics, recommendations
- **Moderation**: Content reporting, user blocking

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        WEB[Web Application<br/>React + TypeScript]
        MOBILE[Mobile Apps<br/>React Native]
    end
    
    subgraph Gateway["API Gateway"]
        NGINX[NGINX Load Balancer]
        RATE[Rate Limiter]
    end
    
    subgraph Application["Application Layer"]
        API[REST API Server<br/>FastAPI + Python]
        WS[WebSocket Server<br/>Socket.io]
        AGENT[AI Agent Service<br/>LangChain + OpenAI]
    end
    
    subgraph Data["Data Layer"]
        PG[(PostgreSQL<br/>Primary DB)]
        REDIS[(Redis<br/>Cache + PubSub)]
        S3[(S3 Storage<br/>Media Files)]
        ES[(Elasticsearch<br/>Search Index)]
    end
    
    subgraph Queue["Message Queue"]
        MQ[RabbitMQ<br/>Job Queue]
        WORKER[Background Workers<br/>Celery]
    end
    
    subgraph Monitoring["Monitoring & Logging"]
        PROM[Prometheus<br/>Metrics]
        GRAF[Grafana<br/>Dashboards]
        ELK[ELK Stack<br/>Logs]
    end
    
    WEB --> NGINX
    MOBILE --> NGINX
    NGINX --> RATE
    RATE --> API
    RATE --> WS
    API --> AGENT
    API --> PG
    API --> REDIS
    API --> S3
    API --> ES
    API --> MQ
    WS --> REDIS
    MQ --> WORKER
    WORKER --> PG
    WORKER --> REDIS
    API --> PROM
    API --> ELK
```

### 2.2 Component Breakdown

#### 2.2.1 Frontend Components
- **Web Application**: React 18.2+, TypeScript 5.0+, Vite
- **Mobile Applications**: React Native 0.72+
- **State Management**: Redux Toolkit + RTK Query
- **Real-time Communication**: Socket.io Client
- **UI Framework**: Material-UI (MUI) v5 or Tailwind CSS v3

#### 2.2.2 Backend Components
- **API Server**: FastAPI 0.104+ (Python 3.11+)
- **WebSocket Server**: Socket.io with Redis adapter
- **Database**: PostgreSQL 15+
- **Cache**: Redis 7.0+ (Cache + PubSub)
- **Message Queue**: RabbitMQ 3.12+ or AWS SQS
- **Background Workers**: Celery 5.3+
- **Search Engine**: Elasticsearch 8.0+
- **Object Storage**: AWS S3 or MinIO
- **API Gateway**: NGINX 1.24+ with rate limiting

#### 2.2.3 Agent Components
- **AI Framework**: LangChain 0.1.0+
- **LLM Provider**: OpenAI GPT-4 or Anthropic Claude
- **Vector Store**: Pinecone or Weaviate (for content recommendations)
- **Agent Tools**: Content moderation, auto-responses, recommendation engine

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | Web UI framework |
| Frontend | TypeScript | 5.0+ | Type safety |
| Frontend | Redux Toolkit | 2.0+ | State management |
| Frontend | Socket.io Client | 4.6+ | Real-time communication |
| Backend | FastAPI | 0.104+ | REST API framework |
| Backend | Python | 3.11+ | Programming language |
| Backend | SQLAlchemy | 2.0+ | ORM |
| Backend | Pydantic | 2.0+ | Data validation |
| Database | PostgreSQL | 15+ | Primary database |
| Cache | Redis | 7.0+ | Caching + PubSub |
| Queue | RabbitMQ | 3.12+ | Message queue |
| Search | Elasticsearch | 8.0+ | Full-text search |
| Storage | AWS S3 | - | Media storage |
| AI/ML | LangChain | 0.1.0+ | Agent framework |
| AI/ML | OpenAI API | GPT-4 | LLM provider |
| Monitoring | Prometheus | 2.45+ | Metrics collection |
| Monitoring | Grafana | 10.0+ | Visualization |
| Logging | ELK Stack | 8.0+ | Log aggregation |

### 2.4 Infrastructure Requirements

- **Compute**: Kubernetes cluster (min 3 nodes) or AWS ECS
- **Database**: RDS PostgreSQL with read replicas
- **Cache**: ElastiCache Redis cluster (multi-AZ)
- **Storage**: S3 bucket with CloudFront CDN
- **Load Balancer**: Application Load Balancer (AWS ALB)
- **Networking**: VPC with public/private subnets
- **Security**: WAF, SSL/TLS certificates, Secrets Manager

---

## 3. Frontend Specifications

### 3.1 Application Structure

```mermaid
graph TD
    APP[App Root]
    APP --> AUTH[Auth Module]
    APP --> LAYOUT[Layout Module]
    
    LAYOUT --> HEADER[Header Component]
    LAYOUT --> SIDEBAR[Sidebar Navigation]
    LAYOUT --> MAIN[Main Content Area]
    
    MAIN --> HOME[Home Feed]
    MAIN --> PROFILE[Profile Page]
    MAIN --> POST[Post Detail]
    MAIN --> NOTIF[Notifications]
    MAIN --> SEARCH[Search Page]
    
    HOME --> POSTLIST[Post List]
    POSTLIST --> POSTCARD[Post Card]
    POSTCARD --> COMMENTS[Comment Section]
    
    AUTH --> LOGIN[Login Form]
    AUTH --> REGISTER[Register Form]
    AUTH --> OAUTH[OAuth Handlers]
```

### 3.2 Page Structure and Routes

| Route | Component | Description | Auth Required |
|-------|-----------|-------------|---------------|
| `/` | HomePage | Main feed with posts | No |
| `/login` | LoginPage | User login | No |
| `/register` | RegisterPage | User registration | No |
| `/feed` | FeedPage | Personalized feed | Yes |
| `/post/:id` | PostDetailPage | Single post view | No |
| `/profile/:username` | ProfilePage | User profile | No |
| `/profile/edit` | EditProfilePage | Edit own profile | Yes |
| `/notifications` | NotificationsPage | Notification center | Yes |
| `/search` | SearchPage | Search users/posts | No |
| `/settings` | SettingsPage | User settings | Yes |
| `/messages` | MessagesPage | Direct messages | Yes |

### 3.3 Key Components

#### 3.3.1 Post Component
```typescript
interface PostProps {
  post: Post;
  onLike: (postId: string) => void;
  onComment: (postId: string, content: string) => void;
  onShare: (postId: string) => void;
  onDelete?: (postId: string) => void;
}
```

Features:
- Display post content (text, images, videos)
- Like/unlike button with count
- Comment count and preview
- Share functionality
- Edit/delete options (for owner)
- Timestamp with relative formatting

#### 3.3.2 Comment Component
```typescript
interface CommentProps {
  comment: Comment;
  postId: string;
  depth: number;
  onReply: (commentId: string, content: string) => void;
  onLike: (commentId: string) => void;
  onDelete?: (commentId: string) => void;
}
```

Features:
- Threaded/nested comments (max depth: 5)
- Reply functionality
- Like/unlike comments
- Edit/delete (for owner)
- Mention support (@username)

#### 3.3.3 Notification Component
```typescript
interface NotificationProps {
  notification: Notification;
  onRead: (notificationId: string) => void;
  onAction?: (notificationId: string, action: string) => void;
}
```

Types:
- New follower
- Post liked
- Comment on post
- Reply to comment
- Mention in post/comment
- System notifications

### 3.4 State Management

#### 3.4.1 Redux Store Structure
```typescript
interface RootState {
  auth: AuthState;          // User authentication state
  user: UserState;          // Current user profile
  posts: PostsState;        // Posts data and pagination
  comments: CommentsState;  // Comments by post
  notifications: NotificationsState;
  ui: UIState;              // Loading, errors, modals
  socket: SocketState;      // WebSocket connection status
}
```

#### 3.4.2 RTK Query API Slices
- `authApi`: Login, register, refresh token
- `postsApi`: CRUD operations for posts
- `commentsApi`: CRUD operations for comments
- `usersApi`: User profiles, follow/unfollow
- `notificationsApi`: Fetch and mark as read

### 3.5 Real-time Integration

#### 3.5.1 WebSocket Events

**Client → Server**
- `authenticate`: Send JWT token
- `subscribe_notifications`: Subscribe to user notifications
- `subscribe_post`: Subscribe to post updates
- `typing_start`: Indicate typing in comments
- `typing_stop`: Stop typing indicator

**Server → Client**
- `notification`: New notification
- `post_updated`: Post content changed
- `post_liked`: New like on subscribed post
- `comment_added`: New comment on subscribed post
- `user_typing`: Another user typing
- `connection_status`: Connection state changes

### 3.6 Performance Optimizations

- **Code Splitting**: Lazy load routes and heavy components
- **Image Optimization**: Progressive loading, WebP format, lazy loading
- **Virtual Scrolling**: Infinite scroll with react-window
- **Memoization**: React.memo, useMemo, useCallback
- **Bundle Optimization**: Tree shaking, minification, compression
- **Service Worker**: Offline support with PWA capabilities
- **CDN**: Serve static assets from CDN

### 3.7 Accessibility Requirements

- WCAG 2.1 Level AA compliance
- Keyboard navigation support
- Screen reader compatibility (ARIA labels)
- Color contrast ratios (4.5:1 minimum)
- Focus indicators
- Alternative text for images

---

## 4. Backend Specifications

### 4.1 API Architecture

**Framework**: FastAPI with async/await pattern  
**API Style**: RESTful with JSON payloads  
**API Version**: v1 (prefix: `/api/v1`)  
**Documentation**: Auto-generated OpenAPI (Swagger UI)

### 4.2 Application Structure

```
backend/
├── app/
│   ├── main.py                 # Application entry point
│   ├── config.py               # Configuration management
│   ├── dependencies.py         # Dependency injection
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── auth.py
│   │   │   │   ├── users.py
│   │   │   │   ├── posts.py
│   │   │   │   ├── comments.py
│   │   │   │   ├── notifications.py
│   │   │   │   └── search.py
│   │   │   └── router.py
│   ├── models/
│   │   ├── user.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   └── notification.py
│   ├── schemas/
│   │   ├── user.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   └── notification.py
│   ├── services/
│   │   ├── auth_service.py
│   │   ├── post_service.py
│   │   ├── comment_service.py
│   │   ├── notification_service.py
│   │   └── search_service.py
│   ├── repositories/
│   │   ├── user_repository.py
│   │   ├── post_repository.py
│   │   └── comment_repository.py
│   ├── core/
│   │   ├── security.py         # JWT, password hashing
│   │   ├── database.py         # Database connection
│   │   ├── cache.py            # Redis connection
│   │   └── exceptions.py       # Custom exceptions
│   ├── tasks/
│   │   ├── celery_app.py
│   │   ├── notification_tasks.py
│   │   └── indexing_tasks.py
│   └── websocket/
│       ├── manager.py          # WebSocket connection manager
│       └── handlers.py         # WebSocket event handlers
├── tests/
├── alembic/                    # Database migrations
├── requirements.txt
└── Dockerfile
```

### 4.3 Authentication & Authorization

#### 4.3.1 Authentication Strategy
- **Method**: JWT (JSON Web Tokens)
- **Access Token**: 15 minutes expiry
- **Refresh Token**: 7 days expiry, stored in httpOnly cookie
- **Token Storage**: Redis blacklist for logout
- **Password Hashing**: bcrypt (cost factor: 12)

#### 4.3.2 OAuth 2.0 Support
- Google OAuth 2.0
- GitHub OAuth 2.0
- Facebook Login

#### 4.3.3 Authorization Levels
- **Public**: Access without authentication
- **Authenticated**: Requires valid JWT token
- **Owner**: Resource owner only
- **Admin**: Administrative privileges
- **Moderator**: Content moderation rights

### 4.4 Database Design

#### 4.4.1 Connection Configuration
- **Connection Pool**: 20 min, 100 max connections
- **Connection Timeout**: 30 seconds
- **Query Timeout**: 60 seconds
- **Read Replicas**: For read-heavy operations
- **Migrations**: Alembic for version control

#### 4.4.2 Indexing Strategy
- B-tree indexes on foreign keys
- Composite indexes on frequently queried columns
- GIN indexes for full-text search (PostgreSQL)
- Partial indexes for soft-deleted records

### 4.5 Caching Strategy

#### 4.5.1 Cache Layers

**1. Application Cache (Redis)**
- User profiles: 5 minutes TTL
- Post feed: 1 minute TTL
- User follower counts: 10 minutes TTL
- Trending topics: 15 minutes TTL

**2. HTTP Cache**
- Static assets: 1 year (immutable)
- API responses: ETag-based validation
- CDN cache: CloudFront with custom TTLs

#### 4.5.2 Cache Invalidation
- **Write-through**: Update cache on write
- **Event-based**: Redis Pub/Sub for cross-service invalidation
- **TTL-based**: Automatic expiration
- **Manual**: API endpoints for cache clearing

### 4.6 Background Jobs

#### 4.6.1 Celery Tasks

| Task | Priority | Schedule | Purpose |
|------|----------|----------|---------|
| `send_notification_email` | High | Immediate | Email notifications |
| `process_media_upload` | Medium | Immediate | Image/video processing |
| `update_search_index` | Medium | 5 min delay | Elasticsearch indexing |
| `calculate_trending` | Low | Every 15 min | Trending posts algorithm |
| `cleanup_expired_tokens` | Low | Daily at 2 AM | Remove expired tokens |
| `aggregate_analytics` | Low | Hourly | Analytics aggregation |
| `backup_user_data` | Low | Daily at 3 AM | Data backup |

#### 4.6.2 Queue Configuration
- **Default Queue**: General tasks
- **Priority Queue**: Time-sensitive tasks
- **Slow Queue**: Long-running tasks
- **Dead Letter Queue**: Failed task handling

### 4.7 Real-time Communication

#### 4.7.1 WebSocket Implementation
- **Protocol**: Socket.io (WebSocket + polling fallback)
- **Authentication**: JWT token in handshake
- **Connection Pooling**: Redis adapter for horizontal scaling
- **Heartbeat**: 25-second ping interval
- **Reconnection**: Exponential backoff (1s, 2s, 4s, 8s, 15s max)

#### 4.7.2 Event Distribution
```python
# Redis Pub/Sub channels
notification:{user_id}  # User-specific notifications
post:{post_id}          # Post-specific updates
global:system           # System-wide announcements
```

### 4.8 Error Handling

#### 4.8.1 Error Response Format
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "timestamp": "2025-10-18T12:00:00Z",
    "request_id": "req_abc123"
  }
}
```

#### 4.8.2 Error Codes
- `AUTHENTICATION_ERROR`: 401 - Invalid or missing credentials
- `AUTHORIZATION_ERROR`: 403 - Insufficient permissions
- `VALIDATION_ERROR`: 422 - Invalid input data
- `NOT_FOUND`: 404 - Resource not found
- `CONFLICT`: 409 - Resource conflict (duplicate)
- `RATE_LIMIT_EXCEEDED`: 429 - Too many requests
- `INTERNAL_ERROR`: 500 - Server error

### 4.9 Rate Limiting

| Endpoint Category | Rate Limit | Window |
|------------------|------------|--------|
| Authentication | 5 requests | 15 minutes |
| Post Creation | 10 requests | 1 hour |
| Comment Creation | 30 requests | 1 hour |
| Profile Updates | 5 requests | 15 minutes |
| Search Queries | 60 requests | 1 minute |
| General API | 100 requests | 1 minute |

**Implementation**: Redis-based sliding window with `slowapi` middleware

---

## 5. Agent Specifications

### 5.1 Agent Purpose

The AI Agent service provides intelligent assistance for:
1. **Content Moderation**: Automated detection of inappropriate content
2. **Smart Recommendations**: Personalized content suggestions
3. **Auto-Response**: Suggested replies for comments
4. **Content Enhancement**: Writing assistance for posts
5. **Sentiment Analysis**: Analyze user sentiment in posts/comments

### 5.2 Agent Architecture

```mermaid
graph LR
    API[Backend API] --> AGENT[Agent Service]
    AGENT --> LLM[LLM Provider<br/>OpenAI/Claude]
    AGENT --> VECTOR[Vector Store<br/>Pinecone]
    AGENT --> TOOLS[Agent Tools]
    
    TOOLS --> MOD[Moderation Tool]
    TOOLS --> REC[Recommendation Tool]
    TOOLS --> GEN[Content Generation]
    TOOLS --> SENT[Sentiment Analysis]
    
    VECTOR --> EMBED[Embeddings<br/>OpenAI Ada-002]
```

### 5.3 Agent Tools

#### 5.3.1 Content Moderation Tool
```python
class ContentModerationTool:
    """
    Analyzes content for policy violations
    """
    input_schema = {
        "content": str,  # Text to moderate
        "content_type": str  # "post" or "comment"
    }
    
    output_schema = {
        "is_safe": bool,
        "violations": List[str],  # ["hate_speech", "spam"]
        "confidence": float,      # 0.0 to 1.0
        "suggested_action": str   # "allow", "flag", "block"
    }
```

**Categories**:
- Hate speech / harassment
- Violence / threats
- Sexual content
- Spam / scams
- Misinformation
- Personal information

#### 5.3.2 Recommendation Tool
```python
class RecommendationTool:
    """
    Generates personalized content recommendations
    """
    input_schema = {
        "user_id": str,
        "count": int,           # Number of recommendations
        "exclude_ids": List[str]  # Already seen posts
    }
    
    output_schema = {
        "recommendations": List[PostSummary],
        "scores": List[float],  # Relevance scores
        "reasoning": str        # Explanation
    }
```

**Algorithm**:
1. Retrieve user interaction history
2. Generate embeddings for user preferences
3. Vector similarity search in post embeddings
4. Re-rank based on recency and engagement
5. Filter out seen content

#### 5.3.3 Smart Reply Tool
```python
class SmartReplyTool:
    """
    Suggests contextual replies to comments
    """
    input_schema = {
        "post_content": str,
        "comment_content": str,
        "user_context": Dict  # User history
    }
    
    output_schema = {
        "suggestions": List[str],  # 3-5 reply options
        "tone": str                # "friendly", "professional", etc.
    }
```

#### 5.3.4 Content Enhancement Tool
```python
class ContentEnhancementTool:
    """
    Improves post quality with suggestions
    """
    input_schema = {
        "draft_content": str,
        "enhancement_type": str  # "grammar", "clarity", "engagement"
    }
    
    output_schema = {
        "enhanced_content": str,
        "changes": List[Change],
        "improvement_score": float
    }
```

### 5.4 Agent Integration Points

#### 5.4.1 API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/agent/moderate` | POST | Content moderation |
| `/api/v1/agent/recommend` | POST | Get recommendations |
| `/api/v1/agent/suggest-reply` | POST | Smart replies |
| `/api/v1/agent/enhance` | POST | Content enhancement |
| `/api/v1/agent/analyze-sentiment` | POST | Sentiment analysis |

#### 5.4.2 Async Processing
- **Immediate**: Moderation (blocking operation)
- **Background**: Recommendations (pre-computed)
- **On-demand**: Smart replies (cached for 5 min)
- **Batch**: Sentiment analysis (daily aggregation)

### 5.5 LLM Configuration

#### 5.5.1 Model Selection
- **Primary**: OpenAI GPT-4 Turbo (gpt-4-turbo-preview)
- **Fallback**: Anthropic Claude 3 Opus
- **Embeddings**: OpenAI text-embedding-3-large

#### 5.5.2 Prompt Engineering
```python
MODERATION_PROMPT = """
You are a content moderator for a social media platform.
Analyze the following content and determine if it violates our policies.

Content: {content}

Policies:
1. No hate speech or harassment
2. No violence or threats
3. No explicit sexual content
4. No spam or scams

Respond in JSON format with:
- is_safe (boolean)
- violations (list of policy violations)
- confidence (0.0 to 1.0)
- suggested_action ("allow", "flag", or "block")
"""
```

### 5.6 Vector Store Configuration

#### 5.6.1 Pinecone Index
- **Index Name**: `social-media-posts`
- **Dimensions**: 3072 (text-embedding-3-large)
- **Metric**: Cosine similarity
- **Pods**: 1x p1.x1 (starter) or s1.x1 (production)

#### 5.6.2 Indexing Strategy
- **Trigger**: New post created or updated
- **Delay**: 5 minutes (batch processing)
- **Metadata**: user_id, created_at, tags, engagement_score
- **TTL**: 90 days for posts

### 5.7 Performance Requirements

- **Moderation**: < 2 seconds response time
- **Recommendations**: < 1 second (cached), < 5 seconds (fresh)
- **Smart Replies**: < 3 seconds
- **Uptime**: 99.9% availability
- **Concurrency**: Handle 100 simultaneous requests

---

## 6. Data Models

### 6.1 Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ POST : creates
    USER ||--o{ COMMENT : writes
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ FOLLOW : follows
    USER ||--o{ FOLLOW : "followed by"
    POST ||--o{ COMMENT : has
    POST ||--o{ POST_LIKE : "liked by"
    POST ||--o{ POST_MEDIA : contains
    COMMENT ||--o{ COMMENT : "replies to"
    COMMENT ||--o{ COMMENT_LIKE : "liked by"
    
    USER {
        uuid id PK
        string username UK
        string email UK
        string password_hash
        string full_name
        text bio
        string avatar_url
        boolean is_verified
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
    
    POST {
        uuid id PK
        uuid user_id FK
        text content
        integer like_count
        integer comment_count
        integer share_count
        boolean is_published
        timestamp published_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    COMMENT {
        uuid id PK
        uuid post_id FK
        uuid user_id FK
        uuid parent_id FK
        text content
        integer like_count
        integer reply_count
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        string type
        json payload
        boolean is_read
        timestamp read_at
        timestamp created_at
    }
    
    FOLLOW {
        uuid id PK
        uuid follower_id FK
        uuid following_id FK
        timestamp created_at
    }
```

### 6.2 Detailed Data Models

#### 6.2.1 User Model

```python
class User(Base):
    __tablename__ = "users"
    
    # Primary Key
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    
    # Authentication
    username: str = Column(String(50), unique=True, nullable=False, index=True)
    email: str = Column(String(255), unique=True, nullable=False, index=True)
    password_hash: str = Column(String(255), nullable=False)
    
    # Profile
    full_name: str = Column(String(100), nullable=True)
    bio: str = Column(Text, nullable=True)
    avatar_url: str = Column(String(500), nullable=True)
    cover_image_url: str = Column(String(500), nullable=True)
    
    # Status
    is_verified: bool = Column(Boolean, default=False)
    is_active: bool = Column(Boolean, default=True)
    is_private: bool = Column(Boolean, default=False)
    
    # Stats (denormalized for performance)
    follower_count: int = Column(Integer, default=0)
    following_count: int = Column(Integer, default=0)
    post_count: int = Column(Integer, default=0)
    
    # Timestamps
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    updated_at: datetime = Column(DateTime(timezone=True), onupdate=func.now())
    last_login_at: datetime = Column(DateTime(timezone=True), nullable=True)
    
    # Indexes
    __table_args__ = (
        Index('idx_username_lower', func.lower(username)),
        Index('idx_email_lower', func.lower(email)),
        Index('idx_created_at', created_at.desc()),
    )
    
    # Constraints
    __table_args__ += (
        CheckConstraint('length(username) >= 3', name='username_min_length'),
        CheckConstraint('length(username) <= 50', name='username_max_length'),
        CheckConstraint("username ~ '^[a-zA-Z0-9_]+$'", name='username_format'),
    )
```

**Validation Rules**:
- Username: 3-50 characters, alphanumeric + underscore, unique, case-insensitive
- Email: Valid email format, unique, case-insensitive
- Password: Min 8 characters, at least 1 uppercase, 1 lowercase, 1 number
- Bio: Max 500 characters
- Full name: Max 100 characters

#### 6.2.2 Post Model

```python
class Post(Base):
    __tablename__ = "posts"
    
    # Primary Key
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    
    # Foreign Keys
    user_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    
    # Content
    content: str = Column(Text, nullable=False)
    content_type: str = Column(String(20), default='text')  # text, image, video, link
    
    # Engagement (denormalized)
    like_count: int = Column(Integer, default=0)
    comment_count: int = Column(Integer, default=0)
    share_count: int = Column(Integer, default=0)
    view_count: int = Column(Integer, default=0)
    
    # Status
    is_published: bool = Column(Boolean, default=True)
    is_pinned: bool = Column(Boolean, default=False)
    
    # Moderation
    moderation_status: str = Column(String(20), default='pending')  # pending, approved, rejected
    moderation_score: float = Column(Float, nullable=True)
    
    # Timestamps
    published_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    updated_at: datetime = Column(DateTime(timezone=True), onupdate=func.now())
    deleted_at: datetime = Column(DateTime(timezone=True), nullable=True)  # Soft delete
    
    # Relationships
    user = relationship("User", back_populates="posts")
    comments = relationship("Comment", back_populates="post", cascade="all, delete-orphan")
    media = relationship("PostMedia", back_populates="post", cascade="all, delete-orphan")
    likes = relationship("PostLike", back_populates="post", cascade="all, delete-orphan")
    
    # Indexes
    __table_args__ = (
        Index('idx_user_id_created', user_id, created_at.desc()),
        Index('idx_published_at', published_at.desc()),
        Index('idx_deleted_at', deleted_at),  # For soft delete queries
        Index('idx_moderation_status', moderation_status),
    )
    
    # Constraints
    __table_args__ += (
        CheckConstraint('length(content) >= 1', name='content_not_empty'),
        CheckConstraint('length(content) <= 5000', name='content_max_length'),
    )
```

**Validation Rules**:
- Content: 1-5000 characters, not empty
- Content type: One of ['text', 'image', 'video', 'link']
- User must be active and not suspended

#### 6.2.3 Comment Model

```python
class Comment(Base):
    __tablename__ = "comments"
    
    # Primary Key
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    
    # Foreign Keys
    post_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('posts.id', ondelete='CASCADE'), nullable=False)
    user_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    parent_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('comments.id', ondelete='CASCADE'), nullable=True)
    
    # Content
    content: str = Column(Text, nullable=False)
    
    # Engagement (denormalized)
    like_count: int = Column(Integer, default=0)
    reply_count: int = Column(Integer, default=0)
    
    # Threading
    depth: int = Column(Integer, default=0)  # 0 = top-level, max 5
    path: str = Column(String(500), nullable=True)  # Materialized path: "parent_id/this_id"
    
    # Timestamps
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    updated_at: datetime = Column(DateTime(timezone=True), onupdate=func.now())
    deleted_at: datetime = Column(DateTime(timezone=True), nullable=True)
    
    # Relationships
    user = relationship("User", back_populates="comments")
    post = relationship("Post", back_populates="comments")
    parent = relationship("Comment", remote_side=[id], backref="replies")
    likes = relationship("CommentLike", back_populates="comment", cascade="all, delete-orphan")
    
    # Indexes
    __table_args__ = (
        Index('idx_post_id_created', post_id, created_at.desc()),
        Index('idx_user_id', user_id),
        Index('idx_parent_id', parent_id),
        Index('idx_path', path),  # For efficient nested comment queries
    )
    
    # Constraints
    __table_args__ += (
        CheckConstraint('length(content) >= 1', name='comment_not_empty'),
        CheckConstraint('length(content) <= 2000', name='comment_max_length'),
        CheckConstraint('depth >= 0 AND depth <= 5', name='comment_max_depth'),
    )
```

**Validation Rules**:
- Content: 1-2000 characters
- Depth: 0-5 levels (prevent infinite nesting)
- Parent must exist if parent_id is set
- Post must exist and not be deleted

#### 6.2.4 Notification Model

```python
class Notification(Base):
    __tablename__ = "notifications"
    
    # Primary Key
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    
    # Foreign Keys
    user_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    actor_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='SET NULL'), nullable=True)
    
    # Notification Details
    type: str = Column(String(50), nullable=False)  # like, comment, follow, mention, system
    entity_type: str = Column(String(50), nullable=True)  # post, comment, user
    entity_id: uuid.UUID = Column(UUID(as_uuid=True), nullable=True)
    
    # Content
    title: str = Column(String(200), nullable=False)
    message: str = Column(Text, nullable=True)
    payload: dict = Column(JSON, nullable=True)  # Additional context data
    
    # Status
    is_read: bool = Column(Boolean, default=False)
    is_sent: bool = Column(Boolean, default=False)  # For push notifications
    
    # Timestamps
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    read_at: datetime = Column(DateTime(timezone=True), nullable=True)
    sent_at: datetime = Column(DateTime(timezone=True), nullable=True)
    
    # Relationships
    user = relationship("User", foreign_keys=[user_id], backref="notifications")
    actor = relationship("User", foreign_keys=[actor_id])
    
    # Indexes
    __table_args__ = (
        Index('idx_user_id_created', user_id, created_at.desc()),
        Index('idx_user_id_is_read', user_id, is_read),
        Index('idx_type', type),
        Index('idx_entity', entity_type, entity_id),
    )
```

**Notification Types**:
- `post_like`: Someone liked your post
- `post_comment`: Someone commented on your post
- `comment_reply`: Someone replied to your comment
- `comment_like`: Someone liked your comment
- `user_follow`: Someone followed you
- `user_mention`: Someone mentioned you
- `system_announcement`: System-wide notification

#### 6.2.5 Follow Model

```python
class Follow(Base):
    __tablename__ = "follows"
    
    # Primary Key
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    
    # Foreign Keys
    follower_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    following_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    
    # Timestamps
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    
    # Relationships
    follower = relationship("User", foreign_keys=[follower_id], backref="following")
    following = relationship("User", foreign_keys=[following_id], backref="followers")
    
    # Indexes
    __table_args__ = (
        Index('idx_follower_id', follower_id),
        Index('idx_following_id', following_id),
        UniqueConstraint('follower_id', 'following_id', name='uq_follow_relationship'),
    )
    
    # Constraints
    __table_args__ += (
        CheckConstraint('follower_id != following_id', name='no_self_follow'),
    )
```

#### 6.2.6 PostLike Model

```python
class PostLike(Base):
    __tablename__ = "post_likes"
    
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    post_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('posts.id', ondelete='CASCADE'), nullable=False)
    user_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    
    # Relationships
    post = relationship("Post", back_populates="likes")
    user = relationship("User")
    
    # Indexes
    __table_args__ = (
        UniqueConstraint('post_id', 'user_id', name='uq_post_like'),
        Index('idx_post_id', post_id),
        Index('idx_user_id', user_id),
    )
```

#### 6.2.7 PostMedia Model

```python
class PostMedia(Base):
    __tablename__ = "post_media"
    
    id: uuid.UUID = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    post_id: uuid.UUID = Column(UUID(as_uuid=True), ForeignKey('posts.id', ondelete='CASCADE'), nullable=False)
    
    # Media Details
    media_type: str = Column(String(20), nullable=False)  # image, video, gif
    url: str = Column(String(500), nullable=False)
    thumbnail_url: str = Column(String(500), nullable=True)
    width: int = Column(Integer, nullable=True)
    height: int = Column(Integer, nullable=True)
    size_bytes: int = Column(Integer, nullable=True)
    duration_seconds: int = Column(Integer, nullable=True)  # For videos
    
    # Processing
    processing_status: str = Column(String(20), default='pending')  # pending, processing, completed, failed
    
    # Order
    display_order: int = Column(Integer, default=0)
    
    created_at: datetime = Column(DateTime(timezone=True), server_default=func.now())
    
    # Relationships
    post = relationship("Post", back_populates="media")
    
    # Indexes
    __table_args__ = (
        Index('idx_post_id_order', post_id, display_order),
    )
```

---

## 7. API Specifications

### 7.1 API Conventions

- **Base URL**: `https://api.connecthub.com/api/v1`
- **Authentication**: Bearer token in `Authorization` header
- **Content Type**: `application/json`
- **Date Format**: ISO 8601 (UTC)
- **Pagination**: Cursor-based for feeds, offset for lists
- **Versioning**: URL path versioning (`/api/v1`, `/api/v2`)

### 7.2 Authentication Endpoints

#### 7.2.1 Register User

**Endpoint**: `POST /auth/register`

**Request**:
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "full_name": "John Doe"
}
```

**Response**: `201 Created`
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "johndoe",
    "email": "john@example.com",
    "full_name": "John Doe",
    "avatar_url": null,
    "is_verified": false,
    "created_at": "2025-10-18T12:00:00Z"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

**Errors**:
- `422`: Validation error (username taken, invalid email)
- `409`: User already exists

#### 7.2.2 Login

**Endpoint**: `POST /auth/login`

**Request**:
```json
{
  "username": "johndoe",
  "password": "SecurePass123!"
}
```

**Response**: `200 OK`
```json
{
  "user": { /* User object */ },
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

**Errors**:
- `401`: Invalid credentials
- `403`: Account suspended or inactive

#### 7.2.3 Refresh Token

**Endpoint**: `POST /auth/refresh`

**Request**:
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response**: `200 OK`
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

#### 7.2.4 Logout

**Endpoint**: `POST /auth/logout`  
**Authentication**: Required

**Response**: `204 No Content`

### 7.3 User Endpoints

#### 7.3.1 Get User Profile

**Endpoint**: `GET /users/{username}`

**Response**: `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "johndoe",
  "full_name": "John Doe",
  "bio": "Software developer and coffee enthusiast",
  "avatar_url": "https://cdn.connecthub.com/avatars/johndoe.jpg",
  "cover_image_url": "https://cdn.connecthub.com/covers/johndoe.jpg",
  "is_verified": true,
  "is_private": false,
  "follower_count": 1520,
  "following_count": 342,
  "post_count": 89,
  "created_at": "2024-01-15T10:30:00Z",
  "is_following": false,
  "is_followed_by": false
}
```

#### 7.3.2 Update Profile

**Endpoint**: `PATCH /users/me`  
**Authentication**: Required

**Request**:
```json
{
  "full_name": "John Doe Jr.",
  "bio": "Updated bio text",
  "avatar_url": "https://cdn.connecthub.com/avatars/new.jpg"
}
```

**Response**: `200 OK` (User object)

#### 7.3.3 Follow User

**Endpoint**: `POST /users/{username}/follow`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "following": true
}
```

#### 7.3.4 Unfollow User

**Endpoint**: `DELETE /users/{username}/follow`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "following": false
}
```

#### 7.3.5 Get User Followers

**Endpoint**: `GET /users/{username}/followers`

**Query Parameters**:
- `limit`: Number of results (default: 20, max: 100)
- `cursor`: Pagination cursor

**Response**: `200 OK`
```json
{
  "data": [
    {
      "id": "...",
      "username": "janedoe",
      "full_name": "Jane Doe",
      "avatar_url": "...",
      "is_verified": true,
      "is_following": false
    }
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6IjEyMyJ9",
    "has_more": true
  }
}
```

### 7.4 Post Endpoints

#### 7.4.1 Create Post

**Endpoint**: `POST /posts`  
**Authentication**: Required

**Request**:
```json
{
  "content": "Just launched my new project! 🚀",
  "media_urls": [
    "https://cdn.connecthub.com/media/abc123.jpg"
  ]
}
```

**Response**: `201 Created`
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "johndoe",
    "full_name": "John Doe",
    "avatar_url": "...",
    "is_verified": true
  },
  "content": "Just launched my new project! 🚀",
  "media": [
    {
      "id": "...",
      "type": "image",
      "url": "https://cdn.connecthub.com/media/abc123.jpg",
      "thumbnail_url": "...",
      "width": 1920,
      "height": 1080
    }
  ],
  "like_count": 0,
  "comment_count": 0,
  "share_count": 0,
  "view_count": 0,
  "is_liked": false,
  "is_bookmarked": false,
  "created_at": "2025-10-18T12:00:00Z",
  "updated_at": "2025-10-18T12:00:00Z"
}
```

**Errors**:
- `422`: Validation error (content too long, invalid media)
- `429`: Rate limit exceeded

#### 7.4.2 Get Post

**Endpoint**: `GET /posts/{post_id}`

**Response**: `200 OK` (Post object)

**Errors**:
- `404`: Post not found or deleted

#### 7.4.3 Update Post

**Endpoint**: `PATCH /posts/{post_id}`  
**Authentication**: Required (Owner only)

**Request**:
```json
{
  "content": "Updated post content"
}
```

**Response**: `200 OK` (Post object)

**Errors**:
- `403`: Not the post owner

#### 7.4.4 Delete Post

**Endpoint**: `DELETE /posts/{post_id}`  
**Authentication**: Required (Owner only)

**Response**: `204 No Content`

#### 7.4.5 Get Feed

**Endpoint**: `GET /posts/feed`  
**Authentication**: Required

**Query Parameters**:
- `limit`: Number of posts (default: 20, max: 50)
- `cursor`: Pagination cursor
- `type`: Feed type (`following`, `discover`, `trending`)

**Response**: `200 OK`
```json
{
  "data": [
    /* Array of Post objects */
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6IjEyMyIsInNjb3JlIjo5ODd9",
    "has_more": true
  }
}
```

#### 7.4.6 Like Post

**Endpoint**: `POST /posts/{post_id}/like`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "is_liked": true,
  "like_count": 1521
}
```

#### 7.4.7 Unlike Post

**Endpoint**: `DELETE /posts/{post_id}/like`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "is_liked": false,
  "like_count": 1520
}
```

### 7.5 Comment Endpoints

#### 7.5.1 Create Comment

**Endpoint**: `POST /posts/{post_id}/comments`  
**Authentication**: Required

**Request**:
```json
{
  "content": "Great post! 👍",
  "parent_id": null
}
```

**Response**: `201 Created`
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440002",
  "post_id": "660e8400-e29b-41d4-a716-446655440001",
  "user": {
    "id": "...",
    "username": "janedoe",
    "full_name": "Jane Doe",
    "avatar_url": "...",
    "is_verified": false
  },
  "content": "Great post! 👍",
  "parent_id": null,
  "depth": 0,
  "like_count": 0,
  "reply_count": 0,
  "is_liked": false,
  "created_at": "2025-10-18T12:05:00Z",
  "updated_at": "2025-10-18T12:05:00Z"
}
```

#### 7.5.2 Get Post Comments

**Endpoint**: `GET /posts/{post_id}/comments`

**Query Parameters**:
- `limit`: Number of comments (default: 20, max: 100)
- `cursor`: Pagination cursor
- `sort`: Sort order (`newest`, `oldest`, `popular`)

**Response**: `200 OK`
```json
{
  "data": [
    /* Array of Comment objects with nested replies */
  ],
  "pagination": {
    "next_cursor": "...",
    "has_more": true
  }
}
```

#### 7.5.3 Update Comment

**Endpoint**: `PATCH /comments/{comment_id}`  
**Authentication**: Required (Owner only)

**Request**:
```json
{
  "content": "Updated comment text"
}
```

**Response**: `200 OK` (Comment object)

#### 7.5.4 Delete Comment

**Endpoint**: `DELETE /comments/{comment_id}`  
**Authentication**: Required (Owner only)

**Response**: `204 No Content`

#### 7.5.5 Like Comment

**Endpoint**: `POST /comments/{comment_id}/like`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "is_liked": true,
  "like_count": 42
}
```

### 7.6 Notification Endpoints

#### 7.6.1 Get Notifications

**Endpoint**: `GET /notifications`  
**Authentication**: Required

**Query Parameters**:
- `limit`: Number of notifications (default: 20, max: 100)
- `cursor`: Pagination cursor
- `type`: Filter by type
- `unread_only`: Boolean (default: false)

**Response**: `200 OK`
```json
{
  "data": [
    {
      "id": "880e8400-e29b-41d4-a716-446655440003",
      "type": "post_like",
      "actor": {
        "id": "...",
        "username": "janedoe",
        "avatar_url": "...",
        "is_verified": false
      },
      "entity_type": "post",
      "entity_id": "660e8400-e29b-41d4-a716-446655440001",
      "title": "janedoe liked your post",
      "message": "Just launched my new project! 🚀",
      "is_read": false,
      "created_at": "2025-10-18T12:10:00Z"
    }
  ],
  "pagination": {
    "next_cursor": "...",
    "has_more": true
  },
  "unread_count": 5
}
```

#### 7.6.2 Mark Notification as Read

**Endpoint**: `PATCH /notifications/{notification_id}/read`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "is_read": true
}
```

#### 7.6.3 Mark All Notifications as Read

**Endpoint**: `POST /notifications/read-all`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "success": true,
  "updated_count": 12
}
```

#### 7.6.4 Get Unread Count

**Endpoint**: `GET /notifications/unread-count`  
**Authentication**: Required

**Response**: `200 OK`
```json
{
  "unread_count": 5
}
```

### 7.7 Search Endpoints

#### 7.7.1 Search

**Endpoint**: `GET /search`

**Query Parameters**:
- `q`: Search query (required)
- `type`: Search type (`all`, `users`, `posts`, `hashtags`)
- `limit`: Number of results (default: 20, max: 50)
- `offset`: Offset for pagination

**Response**: `200 OK`
```json
{
  "users": [
    /* Array of User objects */
  ],
  "posts": [
    /* Array of Post objects */
  ],
  "hashtags": [
    {
      "tag": "technology",
      "post_count": 15234,
      "trending_score": 0.92
    }
  ],
  "pagination": {
    "offset": 0,
    "limit": 20,
    "total": 150,
    "has_more": true
  }
}
```

### 7.8 Media Upload Endpoints

#### 7.8.1 Upload Media

**Endpoint**: `POST /media/upload`  
**Authentication**: Required  
**Content-Type**: `multipart/form-data`

**Request**:
```
file: (binary)
type: "image" | "video"
```

**Response**: `201 Created`
```json
{
  "id": "abc123def456",
  "url": "https://cdn.connecthub.com/media/abc123def456.jpg",
  "thumbnail_url": "https://cdn.connecthub.com/media/thumbs/abc123def456.jpg",
  "type": "image",
  "width": 1920,
  "height": 1080,
  "size_bytes": 245760,
  "processing_status": "completed"
}
```

**Errors**:
- `413`: File too large (max 10MB for images, 100MB for videos)
- `415`: Unsupported media type

### 7.9 WebSocket Events

#### 7.9.1 Connection

**URL**: `wss://api.connecthub.com/ws`

**Authentication**:
```javascript
socket.emit('authenticate', { token: 'JWT_TOKEN' });
```

#### 7.9.2 Event Types

**Client → Server**

| Event | Payload | Description |
|-------|---------|-------------|
| `authenticate` | `{ token: string }` | Authenticate connection |
| `subscribe_notifications` | `{}` | Subscribe to user notifications |
| `subscribe_post` | `{ post_id: string }` | Subscribe to post updates |
| `unsubscribe_post` | `{ post_id: string }` | Unsubscribe from post |
| `typing_start` | `{ post_id: string }` | Start typing in comments |
| `typing_stop` | `{ post_id: string }` | Stop typing |

**Server → Client**

| Event | Payload | Description |
|-------|---------|-------------|
| `authenticated` | `{ user_id: string }` | Authentication successful |
| `notification` | `Notification` | New notification |
| `post_updated` | `{ post_id, update }` | Post content changed |
| `post_liked` | `{ post_id, user, like_count }` | New like |
| `comment_added` | `{ post_id, comment }` | New comment |
| `user_typing` | `{ post_id, user }` | User is typing |
| `connection_status` | `{ status: string }` | Connection state |
| `error` | `{ message: string }` | Error occurred |

---

## 8. Non-Functional Requirements

### 8.1 Performance Requirements

#### 8.1.1 Response Times (95th percentile)
- API requests: < 200ms
- Database queries: < 50ms
- Cache hits: < 10ms
- WebSocket message delivery: < 100ms
- Media upload processing: < 5 seconds (images), < 30 seconds (videos)
- Feed generation: < 500ms

#### 8.1.2 Throughput
- API requests: 10,000 req/sec (peak)
- Concurrent WebSocket connections: 100,000
- Database transactions: 5,000 TPS
- Cache operations: 100,000 ops/sec

#### 8.1.3 Resource Limits
- API payload size: 10MB max
- Image upload: 10MB max
- Video upload: 100MB max
- Post content: 5,000 characters
- Comment content: 2,000 characters
- Bio: 500 characters

### 8.2 Scalability Requirements

#### 8.2.1 Horizontal Scaling
- **API Servers**: Stateless, scale up to 50+ instances
- **WebSocket Servers**: Scale with Redis Pub/Sub adapter
- **Database**: Read replicas (3+), connection pooling
- **Cache**: Redis cluster with sharding
- **Workers**: Auto-scale based on queue depth

#### 8.2.2 Growth Projections
- Year 1: 100K users, 1M posts
- Year 2: 1M users, 10M posts
- Year 3: 10M users, 100M posts

#### 8.2.3 Auto-Scaling Rules
- CPU utilization > 70%: Scale up
- Memory utilization > 80%: Scale up
- Queue depth > 1000: Add workers
- Response time > 500ms: Scale up
- CPU utilization < 30% for 10 min: Scale down

### 8.3 Availability Requirements

#### 8.3.1 Uptime SLAs
- **Overall System**: 99.9% (max 43 minutes downtime/month)
- **API**: 99.95%
- **Database**: 99.99% (RDS Multi-AZ)
- **Cache**: 99.9%
- **Storage**: 99.99% (S3)

#### 8.3.2 Disaster Recovery
- **RTO (Recovery Time Objective)**: 1 hour
- **RPO (Recovery Point Objective)**: 5 minutes
- **Backup Frequency**: Daily full, hourly incremental
- **Backup Retention**: 30 days
- **Geographic Redundancy**: Multi-region deployment

#### 8.3.3 Failover Strategy
- Automated database failover (< 60 seconds)
- Load balancer health checks (10-second interval)
- Circuit breaker for external services
- Graceful degradation for non-critical features

### 8.4 Security Requirements

#### 8.4.1 Authentication & Authorization
- JWT tokens with RS256 signing
- Token rotation every 15 minutes (access token)
- Refresh token rotation on use
- Password hashing with bcrypt (cost 12)
- Multi-factor authentication (optional)
- OAuth 2.0 for third-party logins

#### 8.4.2 Data Protection
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Database encryption (RDS encryption)
- Secrets management (AWS Secrets Manager)
- PII data masking in logs
- GDPR compliance for EU users

#### 8.4.3 API Security
- Rate limiting per user/IP
- CORS configuration
- CSRF protection
- SQL injection prevention (parameterized queries)
- XSS protection (content sanitization)
- DDoS mitigation (WAF, CloudFlare)

#### 8.4.4 Content Security
- Input validation and sanitization
- File upload scanning (virus, malware)
- Content moderation (AI + manual review)
- Spam detection
- User reporting and blocking

#### 8.4.5 Compliance
- GDPR (Data portability, right to be forgotten)
- CCPA (California Consumer Privacy Act)
- COPPA (Children's Online Privacy Protection)
- DMCA (Copyright compliance)
- Terms of Service enforcement

### 8.5 Monitoring & Observability

#### 8.5.1 Metrics Collection
**Infrastructure Metrics** (Prometheus):
- CPU, Memory, Disk, Network usage
- Request rate, error rate, latency (RED metrics)
- Database connections, query performance
- Cache hit/miss ratio
- Queue depth and processing time

**Application Metrics**:
- User registrations, logins
- Posts created, comments, likes
- API endpoint performance
- WebSocket connections
- Background job success/failure rates

**Business Metrics**:
- Daily/Monthly active users (DAU/MAU)
- User engagement (time on site, actions)
- Content creation rate
- Notification delivery rate
- Revenue metrics (if applicable)

#### 8.5.2 Logging
**Structured Logging** (JSON format):
```json
{
  "timestamp": "2025-10-18T12:00:00Z",
  "level": "INFO",
  "service": "api",
  "request_id": "req_abc123",
  "user_id": "550e8400...",
  "endpoint": "POST /api/v1/posts",
  "duration_ms": 145,
  "status_code": 201,
  "message": "Post created successfully"
}
```

**Log Levels**:
- DEBUG: Development debugging
- INFO: Normal operations
- WARNING: Potential issues
- ERROR: Application errors
- CRITICAL: System failures

**Log Aggregation**: ELK Stack (Elasticsearch, Logstash, Kibana)

#### 8.5.3 Alerting

**Critical Alerts** (PagerDuty):
- API error rate > 1%
- Response time > 1 second (p95)
- Database connection failures
- Cache unavailable
- Disk space < 10%

**Warning Alerts** (Slack):
- API error rate > 0.5%
- Response time > 500ms (p95)
- Queue depth > 1000
- CPU/Memory > 80%

**Alert Response Times**:
- Critical: 15 minutes
- High: 1 hour
- Medium: 4 hours
- Low: Next business day

#### 8.5.4 Dashboards

**Operations Dashboard** (Grafana):
- System health overview
- Request rate and latency
- Error rates by endpoint
- Database performance
- Cache performance
- Queue metrics

**Business Dashboard**:
- User growth trends
- Engagement metrics
- Content creation trends
- Top posts/users
- Geographic distribution

### 8.6 Testing Requirements

#### 8.6.1 Unit Tests
- Code coverage: > 80%
- Framework: pytest (Python), Jest (JavaScript)
- Run on every commit
- Test isolation with mocks

#### 8.6.2 Integration Tests
- API endpoint testing
- Database integration
- Cache integration
- WebSocket communication
- Background job processing

#### 8.6.3 End-to-End Tests
- User registration and login
- Post creation flow
- Comment and notification flow
- Follow/unfollow flow
- Framework: Cypress, Playwright

#### 8.6.4 Performance Tests
- Load testing: 10,000 concurrent users
- Stress testing: Peak load + 50%
- Soak testing: 24-hour sustained load
- Framework: k6, Locust

#### 8.6.5 Security Tests
- OWASP Top 10 vulnerabilities
- Penetration testing (quarterly)
- Dependency vulnerability scanning
- Framework: OWASP ZAP, Snyk

### 8.7 Deployment Requirements

#### 8.7.1 Environments
- **Development**: Local development
- **Staging**: Pre-production testing
- **Production**: Live environment
- **DR (Disaster Recovery)**: Backup region

#### 8.7.2 CI/CD Pipeline
1. **Code Commit**: Push to Git repository
2. **Build**: Docker image creation
3. **Test**: Run unit and integration tests
4. **Security Scan**: Dependency and container scanning
5. **Deploy to Staging**: Automated deployment
6. **E2E Tests**: Run end-to-end tests
7. **Approval**: Manual approval for production
8. **Deploy to Production**: Blue-green deployment
9. **Smoke Tests**: Verify critical paths
10. **Monitor**: Watch metrics and logs

**Tools**: GitHub Actions, Jenkins, ArgoCD

#### 8.7.3 Deployment Strategy
- **Blue-Green Deployment**: Zero-downtime deployments
- **Canary Releases**: 5% → 25% → 50% → 100%
- **Rollback**: Automated rollback on failure
- **Database Migrations**: Forward-compatible, run before deployment

#### 8.7.4 Infrastructure as Code
- **Terraform**: Infrastructure provisioning
- **Kubernetes Manifests**: Application deployment
- **Helm Charts**: Package management
- **Version Control**: All IaC in Git

### 8.8 Documentation Requirements

#### 8.8.1 API Documentation
- OpenAPI/Swagger specification
- Interactive API explorer
- Code examples (curl, JavaScript, Python)
- Authentication guide
- Error handling guide

#### 8.8.2 Developer Documentation
- Architecture overview
- Setup and installation guide
- Development workflow
- Testing guide
- Deployment guide
- Troubleshooting guide

#### 8.8.3 Operations Documentation
- Runbooks for common issues
- Monitoring and alerting guide
- Incident response procedures
- Backup and recovery procedures
- Scaling guide

#### 8.8.4 User Documentation
- API usage guide
- WebSocket integration guide
- Best practices
- Rate limits and quotas
- Terms of Service and Privacy Policy

---

## 9. Deployment Architecture

### 9.1 Cloud Infrastructure (AWS)

```mermaid
graph TB
    subgraph Internet
        USER[Users]
        CDN[CloudFront CDN]
    end
    
    subgraph "VPC - us-east-1"
        subgraph "Public Subnets"
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        
        subgraph "Private Subnets - EKS Cluster"
            API[API Pods<br/>3+ replicas]
            WS[WebSocket Pods<br/>3+ replicas]
            WORKER[Worker Pods<br/>Auto-scaling]
        end
        
        subgraph "Data Subnets"
            RDS[(RDS PostgreSQL<br/>Multi-AZ)]
            REDIS[(ElastiCache Redis<br/>Cluster)]
        end
    end
    
    subgraph "External Services"
        S3[S3 Bucket<br/>Media Storage]
        ES_CLOUD[Elasticsearch<br/>Service]
        SECRETS[Secrets Manager]
    end
    
    USER --> CDN
    CDN --> ALB
    ALB --> API
    ALB --> WS
    API --> RDS
    API --> REDIS
    API --> S3
    API --> ES_CLOUD
    API --> SECRETS
    WS --> REDIS
    WORKER --> RDS
    WORKER --> REDIS
```

### 9.2 Container Orchestration (Kubernetes)

**Cluster Configuration**:
- **Nodes**: 3-10 nodes (t3.large minimum)
- **Node Auto-scaling**: 3 min, 10 max
- **Namespaces**: production, staging, monitoring
- **Ingress**: NGINX Ingress Controller
- **Service Mesh**: Istio (optional, for advanced routing)

**Resource Requests/Limits**:
```yaml
API Pods:
  requests: { cpu: 500m, memory: 1Gi }
  limits: { cpu: 2000m, memory: 4Gi }

WebSocket Pods:
  requests: { cpu: 500m, memory: 1Gi }
  limits: { cpu: 1000m, memory: 2Gi }

Worker Pods:
  requests: { cpu: 250m, memory: 512Mi }
  limits: { cpu: 1000m, memory: 2Gi }
```

### 9.3 Estimated Costs (Monthly)

| Service | Configuration | Estimated Cost |
|---------|--------------|----------------|
| EKS Cluster | 3 t3.large nodes | $200 |
| RDS PostgreSQL | db.r5.large Multi-AZ | $350 |
| ElastiCache Redis | cache.m5.large cluster | $200 |
| S3 Storage | 1TB + transfer | $50 |
| CloudFront CDN | 1TB transfer | $85 |
| ALB | 2 load balancers | $40 |
| Elasticsearch | Medium instance | $150 |
| Monitoring | Prometheus + Grafana | $50 |
| **Total** | | **~$1,125/month** |

*Note: Costs scale with usage and may vary significantly based on traffic*

---

## 10. Success Criteria

### 10.1 Technical Success Metrics

- **Performance**: 95% of API requests < 200ms
- **Availability**: 99.9% uptime achieved
- **Scalability**: Support 100K concurrent users
- **Security**: Zero critical vulnerabilities
- **Test Coverage**: > 80% code coverage
- **Deployment**: < 5 minutes deployment time

### 10.2 Business Success Metrics

- **User Acquisition**: 10K users in first 3 months
- **Engagement**: DAU/MAU ratio > 30%
- **Content Creation**: Average 2 posts per user per week
- **Retention**: 60% user retention after 30 days
- **Performance**: < 1% API error rate

### 10.3 User Experience Metrics

- **Page Load**: < 2 seconds
- **Time to Interactive**: < 3 seconds
- **Notification Delivery**: < 1 second
- **User Satisfaction**: > 4.0/5.0 rating

---

## 11. Assumptions and Constraints

### 11.1 Assumptions

1. Users have modern browsers (Chrome, Firefox, Safari, Edge - last 2 versions)
2. Average post size: 200 characters
3. Average image size: 2MB
4. 10% of users post daily, 30% comment daily
5. Peak traffic: 3x average load
6. Internet connectivity available for real-time features

### 11.2 Constraints

1. **Budget**: Maximum $2,000/month for infrastructure
2. **Timeline**: MVP in 3 months, full launch in 6 months
3. **Team**: 2 frontend, 2 backend, 1 DevOps, 1 AI/ML engineer
4. **Compliance**: GDPR and CCPA compliance required
5. **Technology**: Must use open-source components where possible
6. **Vendor Lock-in**: Minimize AWS-specific services for portability

### 11.3 Technical Debt

1. **Phase 1**: Basic features, minimal optimization
2. **Phase 2**: Performance optimization, caching, CDN
3. **Phase 3**: Advanced features, AI recommendations, analytics
4. **Ongoing**: Security updates, dependency management, refactoring

---

## 12. Future Enhancements

### 12.1 Planned Features (Post-MVP)

1. **Direct Messaging**: 1-on-1 and group chat
2. **Stories**: 24-hour ephemeral content
3. **Live Streaming**: Real-time video broadcasting
4. **Polls**: Interactive polls in posts
5. **Scheduled Posts**: Post scheduling and drafts
6. **Advanced Analytics**: User and content analytics
7. **Monetization**: Subscriptions, ads, creator funds
8. **Mobile Apps**: Native iOS and Android apps
9. **Email Notifications**: Digest emails, newsletters
10. **Hashtag Trending**: Real-time trending topics

### 12.2 Technical Improvements

1. **GraphQL API**: Alternative to REST for flexible queries
2. **gRPC**: Internal service communication
3. **Event Sourcing**: CQRS pattern for complex workflows
4. **Machine Learning**: Advanced recommendation algorithms
5. **Edge Computing**: Cloudflare Workers for edge processing
6. **Progressive Web App**: Offline support, push notifications
7. **Internationalization**: Multi-language support
8. **Accessibility**: WCAG 2.2 Level AAA compliance

---

## 13. Appendix

### 13.1 Glossary

- **JWT**: JSON Web Token - Token-based authentication
- **REST**: Representational State Transfer - API architecture
- **CRUD**: Create, Read, Update, Delete - Basic operations
- **DAU/MAU**: Daily/Monthly Active Users
- **SLA**: Service Level Agreement
- **RTO/RPO**: Recovery Time/Point Objective
- **CDN**: Content Delivery Network
- **PII**: Personally Identifiable Information

### 13.2 References

- FastAPI Documentation: https://fastapi.tiangolo.com/
- React Documentation: https://react.dev/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Redis Documentation: https://redis.io/docs/
- LangChain Documentation: https://python.langchain.com/
- AWS Best Practices: https://aws.amazon.com/architecture/well-architected/

### 13.3 Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-18 | AI Agent | Initial contract creation |

---

**Contract Status**: Draft  
**Approval Required**: Yes  
**Next Review Date**: 2025-10-25

---

*This service contract is a living document and should be updated as requirements evolve.*
